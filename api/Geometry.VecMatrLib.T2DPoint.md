# <a id="Geometry_VecMatrLib_T2DPoint"></a> Struct T2DPoint

Namespace: [Geometry.VecMatrLib](Geometry.VecMatrLib.md)  
Assembly: Geometry.VecMatrLib.dll  

```csharp
public readonly struct T2DPoint
```

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Constructors

### <a id="Geometry_VecMatrLib_T2DPoint__ctor_System_Double_System_Double_"></a> T2DPoint\(double, double\)

```csharp
public T2DPoint(double X, double Y)
```

#### Parameters

`X` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Y` [double](https://learn.microsoft.com/dotnet/api/system.double)

## Properties

### <a id="Geometry_VecMatrLib_T2DPoint_Length"></a> Length

```csharp
public double Length { get; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="Geometry_VecMatrLib_T2DPoint_LengthSquared"></a> LengthSquared

```csharp
public double LengthSquared { get; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="Geometry_VecMatrLib_T2DPoint_Unit"></a> Unit

```csharp
public static T2DPoint Unit { get; }
```

#### Property Value

 [T2DPoint](Geometry.VecMatrLib.T2DPoint.md)

### <a id="Geometry_VecMatrLib_T2DPoint_UnitX"></a> UnitX

```csharp
public static T2DPoint UnitX { get; }
```

#### Property Value

 [T2DPoint](Geometry.VecMatrLib.T2DPoint.md)

### <a id="Geometry_VecMatrLib_T2DPoint_UnitY"></a> UnitY

```csharp
public static T2DPoint UnitY { get; }
```

#### Property Value

 [T2DPoint](Geometry.VecMatrLib.T2DPoint.md)

### <a id="Geometry_VecMatrLib_T2DPoint_X"></a> X

```csharp
public double X { get; init; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="Geometry_VecMatrLib_T2DPoint_Y"></a> Y

```csharp
public double Y { get; init; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="Geometry_VecMatrLib_T2DPoint_Zero"></a> Zero

```csharp
public static T2DPoint Zero { get; }
```

#### Property Value

 [T2DPoint](Geometry.VecMatrLib.T2DPoint.md)

### <a id="Geometry_VecMatrLib_T2DPoint_Item_System_Int32_"></a> this\[int\]

```csharp
public double this[int index] { get; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

## Methods

### <a id="Geometry_VecMatrLib_T2DPoint_Distance_Geometry_VecMatrLib_T2DPoint_Geometry_VecMatrLib_T2DPoint_"></a> Distance\(T2DPoint, T2DPoint\)

```csharp
public static double Distance(T2DPoint p1, T2DPoint p2)
```

#### Parameters

`p1` [T2DPoint](Geometry.VecMatrLib.T2DPoint.md)

`p2` [T2DPoint](Geometry.VecMatrLib.T2DPoint.md)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="Geometry_VecMatrLib_T2DPoint_DistanceSquared_Geometry_VecMatrLib_T2DPoint_Geometry_VecMatrLib_T2DPoint_"></a> DistanceSquared\(T2DPoint, T2DPoint\)

```csharp
public static double DistanceSquared(T2DPoint p1, T2DPoint p2)
```

#### Parameters

`p1` [T2DPoint](Geometry.VecMatrLib.T2DPoint.md)

`p2` [T2DPoint](Geometry.VecMatrLib.T2DPoint.md)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="Geometry_VecMatrLib_T2DPoint_Equals_System_Object_"></a> Equals\(object\)

```csharp
public override bool Equals(object obj)
```

#### Parameters

`obj` [object](https://learn.microsoft.com/dotnet/api/system.object)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Geometry_VecMatrLib_T2DPoint_Equals_Geometry_VecMatrLib_T2DPoint_"></a> Equals\(T2DPoint\)

```csharp
public bool Equals(T2DPoint p)
```

#### Parameters

`p` [T2DPoint](Geometry.VecMatrLib.T2DPoint.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Geometry_VecMatrLib_T2DPoint_Equals_Geometry_VecMatrLib_T2DPoint_Geometry_VecMatrLib_T2DPoint_"></a> Equals\(T2DPoint, T2DPoint\)

```csharp
public static bool Equals(T2DPoint p1, T2DPoint p2)
```

#### Parameters

`p1` [T2DPoint](Geometry.VecMatrLib.T2DPoint.md)

`p2` [T2DPoint](Geometry.VecMatrLib.T2DPoint.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Geometry_VecMatrLib_T2DPoint_Equals_Geometry_VecMatrLib_T2DPoint_Geometry_VecMatrLib_T2DPoint_System_Double_"></a> Equals\(T2DPoint, T2DPoint, double\)

```csharp
public static bool Equals(T2DPoint p1, T2DPoint p2, double tolerance)
```

#### Parameters

`p1` [T2DPoint](Geometry.VecMatrLib.T2DPoint.md)

`p2` [T2DPoint](Geometry.VecMatrLib.T2DPoint.md)

`tolerance` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Geometry_VecMatrLib_T2DPoint_GetHashCode"></a> GetHashCode\(\)

```csharp
public override int GetHashCode()
```

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="Geometry_VecMatrLib_T2DPoint_GetLength_Geometry_VecMatrLib_T2DPoint_"></a> GetLength\(T2DPoint\)

```csharp
public static double GetLength(T2DPoint v)
```

#### Parameters

`v` [T2DPoint](Geometry.VecMatrLib.T2DPoint.md)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="Geometry_VecMatrLib_T2DPoint_Lerp_Geometry_VecMatrLib_T2DPoint_Geometry_VecMatrLib_T2DPoint_System_Double_"></a> Lerp\(T2DPoint, T2DPoint, double\)

```csharp
public static T2DPoint Lerp(T2DPoint p1, T2DPoint p2, double t)
```

#### Parameters

`p1` [T2DPoint](Geometry.VecMatrLib.T2DPoint.md)

`p2` [T2DPoint](Geometry.VecMatrLib.T2DPoint.md)

`t` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [T2DPoint](Geometry.VecMatrLib.T2DPoint.md)

### <a id="Geometry_VecMatrLib_T2DPoint_LerpNormal_Geometry_VecMatrLib_T2DPoint_Geometry_VecMatrLib_T2DPoint_System_Double_"></a> LerpNormal\(T2DPoint, T2DPoint, double\)

```csharp
public static T2DPoint LerpNormal(T2DPoint n1, T2DPoint n2, double t)
```

#### Parameters

`n1` [T2DPoint](Geometry.VecMatrLib.T2DPoint.md)

`n2` [T2DPoint](Geometry.VecMatrLib.T2DPoint.md)

`t` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [T2DPoint](Geometry.VecMatrLib.T2DPoint.md)

### <a id="Geometry_VecMatrLib_T2DPoint_Norm_Geometry_VecMatrLib_T2DPoint_"></a> Norm\(T2DPoint\)

```csharp
public static T2DPoint Norm(T2DPoint v)
```

#### Parameters

`v` [T2DPoint](Geometry.VecMatrLib.T2DPoint.md)

#### Returns

 [T2DPoint](Geometry.VecMatrLib.T2DPoint.md)

### <a id="Geometry_VecMatrLib_T2DPoint_ToString"></a> ToString\(\)

```csharp
public override string ToString()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="Geometry_VecMatrLib_T2DPoint_VmV_Geometry_VecMatrLib_T2DPoint_Geometry_VecMatrLib_T2DPoint_"></a> VmV\(T2DPoint, T2DPoint\)

```csharp
public static double VmV(T2DPoint v1, T2DPoint v2)
```

#### Parameters

`v1` [T2DPoint](Geometry.VecMatrLib.T2DPoint.md)

`v2` [T2DPoint](Geometry.VecMatrLib.T2DPoint.md)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="Geometry_VecMatrLib_T2DPoint_VxV_Geometry_VecMatrLib_T2DPoint_Geometry_VecMatrLib_T2DPoint_"></a> VxV\(T2DPoint, T2DPoint\)

```csharp
public static double VxV(T2DPoint v1, T2DPoint v2)
```

#### Parameters

`v1` [T2DPoint](Geometry.VecMatrLib.T2DPoint.md)

`v2` [T2DPoint](Geometry.VecMatrLib.T2DPoint.md)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

## Operators

### <a id="Geometry_VecMatrLib_T2DPoint_op_Addition_Geometry_VecMatrLib_T2DPoint_Geometry_VecMatrLib_T2DPoint_"></a> operator \+\(T2DPoint, T2DPoint\)

```csharp
public static T2DPoint operator +(T2DPoint p1, T2DPoint p2)
```

#### Parameters

`p1` [T2DPoint](Geometry.VecMatrLib.T2DPoint.md)

`p2` [T2DPoint](Geometry.VecMatrLib.T2DPoint.md)

#### Returns

 [T2DPoint](Geometry.VecMatrLib.T2DPoint.md)

### <a id="Geometry_VecMatrLib_T2DPoint_op_Division_Geometry_VecMatrLib_T2DPoint_System_Double_"></a> operator /\(T2DPoint, double\)

```csharp
public static T2DPoint operator /(T2DPoint p1, double k)
```

#### Parameters

`p1` [T2DPoint](Geometry.VecMatrLib.T2DPoint.md)

`k` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [T2DPoint](Geometry.VecMatrLib.T2DPoint.md)

### <a id="Geometry_VecMatrLib_T2DPoint_op_Equality_Geometry_VecMatrLib_T2DPoint_Geometry_VecMatrLib_T2DPoint_"></a> operator ==\(T2DPoint, T2DPoint\)

```csharp
public static bool operator ==(T2DPoint p1, T2DPoint p2)
```

#### Parameters

`p1` [T2DPoint](Geometry.VecMatrLib.T2DPoint.md)

`p2` [T2DPoint](Geometry.VecMatrLib.T2DPoint.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Geometry_VecMatrLib_T2DPoint_op_Implicit_System_ValueTuple_System_Double_System_Double___Geometry_VecMatrLib_T2DPoint"></a> implicit operator T2DPoint\(\(double X, double Y\)\)

```csharp
public static implicit operator T2DPoint((double X, double Y) p)
```

#### Parameters

`p` \([double](https://learn.microsoft.com/dotnet/api/system.double) [X](https://learn.microsoft.com/dotnet/api/system.valuetuple\-system.double,system.double\-.x), [double](https://learn.microsoft.com/dotnet/api/system.double) [Y](https://learn.microsoft.com/dotnet/api/system.valuetuple\-system.double,system.double\-.y)\)

#### Returns

 [T2DPoint](Geometry.VecMatrLib.T2DPoint.md)

### <a id="Geometry_VecMatrLib_T2DPoint_op_Implicit_Geometry_VecMatrLib_T2DPoint__STTypes_TST2DPoint"></a> implicit operator TST2DPoint\(T2DPoint\)

```csharp
public static implicit operator TST2DPoint(T2DPoint p)
```

#### Parameters

`p` [T2DPoint](Geometry.VecMatrLib.T2DPoint.md)

#### Returns

 [TST2DPoint](STTypes.TST2DPoint.md)

### <a id="Geometry_VecMatrLib_T2DPoint_op_Implicit_STTypes_TST2DPoint__Geometry_VecMatrLib_T2DPoint"></a> implicit operator T2DPoint\(TST2DPoint\)

```csharp
public static implicit operator T2DPoint(TST2DPoint p)
```

#### Parameters

`p` [TST2DPoint](STTypes.TST2DPoint.md)

#### Returns

 [T2DPoint](Geometry.VecMatrLib.T2DPoint.md)

### <a id="Geometry_VecMatrLib_T2DPoint_op_Inequality_Geometry_VecMatrLib_T2DPoint_Geometry_VecMatrLib_T2DPoint_"></a> operator \!=\(T2DPoint, T2DPoint\)

```csharp
public static bool operator !=(T2DPoint p1, T2DPoint p2)
```

#### Parameters

`p1` [T2DPoint](Geometry.VecMatrLib.T2DPoint.md)

`p2` [T2DPoint](Geometry.VecMatrLib.T2DPoint.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Geometry_VecMatrLib_T2DPoint_op_Multiply_System_Double_Geometry_VecMatrLib_T2DPoint_"></a> operator \*\(double, T2DPoint\)

```csharp
public static T2DPoint operator *(double k, T2DPoint p2)
```

#### Parameters

`k` [double](https://learn.microsoft.com/dotnet/api/system.double)

`p2` [T2DPoint](Geometry.VecMatrLib.T2DPoint.md)

#### Returns

 [T2DPoint](Geometry.VecMatrLib.T2DPoint.md)

### <a id="Geometry_VecMatrLib_T2DPoint_op_Multiply_Geometry_VecMatrLib_T2DPoint_System_Double_"></a> operator \*\(T2DPoint, double\)

```csharp
public static T2DPoint operator *(T2DPoint p1, double k)
```

#### Parameters

`p1` [T2DPoint](Geometry.VecMatrLib.T2DPoint.md)

`k` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [T2DPoint](Geometry.VecMatrLib.T2DPoint.md)

### <a id="Geometry_VecMatrLib_T2DPoint_op_Subtraction_Geometry_VecMatrLib_T2DPoint_Geometry_VecMatrLib_T2DPoint_"></a> operator \-\(T2DPoint, T2DPoint\)

```csharp
public static T2DPoint operator -(T2DPoint p1, T2DPoint p2)
```

#### Parameters

`p1` [T2DPoint](Geometry.VecMatrLib.T2DPoint.md)

`p2` [T2DPoint](Geometry.VecMatrLib.T2DPoint.md)

#### Returns

 [T2DPoint](Geometry.VecMatrLib.T2DPoint.md)

### <a id="Geometry_VecMatrLib_T2DPoint_op_UnaryNegation_Geometry_VecMatrLib_T2DPoint_"></a> operator \-\(T2DPoint\)

```csharp
public static T2DPoint operator -(T2DPoint p)
```

#### Parameters

`p` [T2DPoint](Geometry.VecMatrLib.T2DPoint.md)

#### Returns

 [T2DPoint](Geometry.VecMatrLib.T2DPoint.md)

