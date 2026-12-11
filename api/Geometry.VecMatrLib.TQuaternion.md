# <a id="Geometry_VecMatrLib_TQuaternion"></a> Struct TQuaternion

Namespace: [Geometry.VecMatrLib](Geometry.VecMatrLib.md)  
Assembly: Geometry.VecMatrLib.dll  

```csharp
public readonly struct TQuaternion
```

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Constructors

### <a id="Geometry_VecMatrLib_TQuaternion__ctor_System_Double_System_Double_System_Double_System_Double_"></a> TQuaternion\(double, double, double, double\)

```csharp
public TQuaternion(double X, double Y, double Z, double W)
```

#### Parameters

`X` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Y` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Z` [double](https://learn.microsoft.com/dotnet/api/system.double)

`W` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="Geometry_VecMatrLib_TQuaternion__ctor_Geometry_VecMatrLib_T3DPoint_System_Double_"></a> TQuaternion\(T3DPoint, double\)

```csharp
public TQuaternion(T3DPoint Axis, double Angle)
```

#### Parameters

`Axis` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

`Angle` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="Geometry_VecMatrLib_TQuaternion__ctor_System_Double_System_Double_System_Double_"></a> TQuaternion\(double, double, double\)

```csharp
public TQuaternion(double roll, double pitch, double yaw)
```

#### Parameters

`roll` [double](https://learn.microsoft.com/dotnet/api/system.double)

`pitch` [double](https://learn.microsoft.com/dotnet/api/system.double)

`yaw` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="Geometry_VecMatrLib_TQuaternion__ctor_Geometry_VecMatrLib_T3DPoint_Geometry_VecMatrLib_T3DPoint_Geometry_VecMatrLib_T3DPoint_"></a> TQuaternion\(T3DPoint, T3DPoint, T3DPoint\)

```csharp
public TQuaternion(T3DPoint vX, T3DPoint vY, T3DPoint vZ)
```

#### Parameters

`vX` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

`vY` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

`vZ` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

### <a id="Geometry_VecMatrLib_TQuaternion__ctor_Geometry_VecMatrLib_T3DMatrix_"></a> TQuaternion\(T3DMatrix\)

```csharp
public TQuaternion(T3DMatrix m)
```

#### Parameters

`m` [T3DMatrix](Geometry.VecMatrLib.T3DMatrix.md)

## Fields

### <a id="Geometry_VecMatrLib_TQuaternion_Unit"></a> Unit

```csharp
public static TQuaternion Unit
```

#### Field Value

 [TQuaternion](Geometry.VecMatrLib.TQuaternion.md)

### <a id="Geometry_VecMatrLib_TQuaternion_Zero"></a> Zero

```csharp
public static TQuaternion Zero
```

#### Field Value

 [TQuaternion](Geometry.VecMatrLib.TQuaternion.md)

## Properties

### <a id="Geometry_VecMatrLib_TQuaternion_W"></a> W

```csharp
public double W { get; init; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="Geometry_VecMatrLib_TQuaternion_X"></a> X

```csharp
public double X { get; init; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="Geometry_VecMatrLib_TQuaternion_Y"></a> Y

```csharp
public double Y { get; init; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="Geometry_VecMatrLib_TQuaternion_Z"></a> Z

```csharp
public double Z { get; init; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

## Methods

### <a id="Geometry_VecMatrLib_TQuaternion_Lerp_Geometry_VecMatrLib_TQuaternion_Geometry_VecMatrLib_TQuaternion_System_Double_"></a> Lerp\(TQuaternion, TQuaternion, double\)

```csharp
public static TQuaternion Lerp(TQuaternion a, TQuaternion b, double t)
```

#### Parameters

`a` [TQuaternion](Geometry.VecMatrLib.TQuaternion.md)

`b` [TQuaternion](Geometry.VecMatrLib.TQuaternion.md)

`t` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [TQuaternion](Geometry.VecMatrLib.TQuaternion.md)

### <a id="Geometry_VecMatrLib_TQuaternion_Norm_Geometry_VecMatrLib_TQuaternion_"></a> Norm\(TQuaternion\)

```csharp
public static TQuaternion Norm(TQuaternion q)
```

#### Parameters

`q` [TQuaternion](Geometry.VecMatrLib.TQuaternion.md)

#### Returns

 [TQuaternion](Geometry.VecMatrLib.TQuaternion.md)

### <a id="Geometry_VecMatrLib_TQuaternion_SLerp_Geometry_VecMatrLib_TQuaternion_Geometry_VecMatrLib_TQuaternion_System_Double_"></a> SLerp\(TQuaternion, TQuaternion, double\)

```csharp
public static TQuaternion SLerp(TQuaternion a, TQuaternion b, double t)
```

#### Parameters

`a` [TQuaternion](Geometry.VecMatrLib.TQuaternion.md)

`b` [TQuaternion](Geometry.VecMatrLib.TQuaternion.md)

`t` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [TQuaternion](Geometry.VecMatrLib.TQuaternion.md)

### <a id="Geometry_VecMatrLib_TQuaternion_ToMatrix_Geometry_VecMatrLib_T3DPoint_"></a> ToMatrix\(T3DPoint\)

```csharp
public T3DMatrix ToMatrix(T3DPoint position)
```

#### Parameters

`position` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

#### Returns

 [T3DMatrix](Geometry.VecMatrLib.T3DMatrix.md)

### <a id="Geometry_VecMatrLib_TQuaternion_ToMatrix"></a> ToMatrix\(\)

```csharp
public T3DMatrix ToMatrix()
```

#### Returns

 [T3DMatrix](Geometry.VecMatrLib.T3DMatrix.md)

### <a id="Geometry_VecMatrLib_TQuaternion_ToString"></a> ToString\(\)

```csharp
public override string ToString()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="Geometry_VecMatrLib_TQuaternion_ToVector"></a> ToVector\(\)

```csharp
public T3DPoint ToVector()
```

#### Returns

 [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

### <a id="Geometry_VecMatrLib_TQuaternion_TryNorm_Geometry_VecMatrLib_TQuaternion__System_Double_"></a> TryNorm\(ref TQuaternion, double\)

```csharp
public static bool TryNorm(ref TQuaternion q, double Tol = 0)
```

#### Parameters

`q` [TQuaternion](Geometry.VecMatrLib.TQuaternion.md)

`Tol` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Geometry_VecMatrLib_TQuaternion_q_mul_q_Geometry_VecMatrLib_TQuaternion_Geometry_VecMatrLib_TQuaternion_"></a> q\_mul\_q\(TQuaternion, TQuaternion\)

```csharp
public static double q_mul_q(TQuaternion q1, TQuaternion q2)
```

#### Parameters

`q1` [TQuaternion](Geometry.VecMatrLib.TQuaternion.md)

`q2` [TQuaternion](Geometry.VecMatrLib.TQuaternion.md)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="Geometry_VecMatrLib_TQuaternion_q_x_q_Geometry_VecMatrLib_TQuaternion_Geometry_VecMatrLib_TQuaternion_"></a> q\_x\_q\(TQuaternion, TQuaternion\)

```csharp
public static TQuaternion q_x_q(TQuaternion q1, TQuaternion q2)
```

#### Parameters

`q1` [TQuaternion](Geometry.VecMatrLib.TQuaternion.md)

`q2` [TQuaternion](Geometry.VecMatrLib.TQuaternion.md)

#### Returns

 [TQuaternion](Geometry.VecMatrLib.TQuaternion.md)

## Operators

### <a id="Geometry_VecMatrLib_TQuaternion_op_Addition_Geometry_VecMatrLib_TQuaternion_Geometry_VecMatrLib_TQuaternion_"></a> operator \+\(TQuaternion, TQuaternion\)

```csharp
public static TQuaternion operator +(TQuaternion q1, TQuaternion q2)
```

#### Parameters

`q1` [TQuaternion](Geometry.VecMatrLib.TQuaternion.md)

`q2` [TQuaternion](Geometry.VecMatrLib.TQuaternion.md)

#### Returns

 [TQuaternion](Geometry.VecMatrLib.TQuaternion.md)

### <a id="Geometry_VecMatrLib_TQuaternion_op_Multiply_System_Double_Geometry_VecMatrLib_TQuaternion_"></a> operator \*\(double, TQuaternion\)

```csharp
public static TQuaternion operator *(double s, TQuaternion q)
```

#### Parameters

`s` [double](https://learn.microsoft.com/dotnet/api/system.double)

`q` [TQuaternion](Geometry.VecMatrLib.TQuaternion.md)

#### Returns

 [TQuaternion](Geometry.VecMatrLib.TQuaternion.md)

### <a id="Geometry_VecMatrLib_TQuaternion_op_Subtraction_Geometry_VecMatrLib_TQuaternion_Geometry_VecMatrLib_TQuaternion_"></a> operator \-\(TQuaternion, TQuaternion\)

```csharp
public static TQuaternion operator -(TQuaternion q1, TQuaternion q2)
```

#### Parameters

`q1` [TQuaternion](Geometry.VecMatrLib.TQuaternion.md)

`q2` [TQuaternion](Geometry.VecMatrLib.TQuaternion.md)

#### Returns

 [TQuaternion](Geometry.VecMatrLib.TQuaternion.md)

