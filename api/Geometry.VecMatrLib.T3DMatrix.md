# <a id="Geometry_VecMatrLib_T3DMatrix"></a> Struct T3DMatrix

Namespace: [Geometry.VecMatrLib](Geometry.VecMatrLib.md)  
Assembly: Geometry.VecMatrLib.dll  

```csharp
public struct T3DMatrix
```

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Constructors

### <a id="Geometry_VecMatrLib_T3DMatrix__ctor_Geometry_VecMatrLib_T3DPoint_Geometry_VecMatrLib_T3DPoint_Geometry_VecMatrLib_T3DPoint_Geometry_VecMatrLib_T3DPoint_System_Double_System_Double_System_Double_System_Double_"></a> T3DMatrix\(T3DPoint, T3DPoint, T3DPoint, T3DPoint, double, double, double, double\)

```csharp
public T3DMatrix(T3DPoint vT, T3DPoint vX, T3DPoint vY, T3DPoint vZ, double A, double B, double C, double D)
```

#### Parameters

`vT` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

`vX` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

`vY` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

`vZ` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

`A` [double](https://learn.microsoft.com/dotnet/api/system.double)

`B` [double](https://learn.microsoft.com/dotnet/api/system.double)

`C` [double](https://learn.microsoft.com/dotnet/api/system.double)

`D` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="Geometry_VecMatrLib_T3DMatrix__ctor_Geometry_VecMatrLib_T3DPoint_Geometry_VecMatrLib_T3DPoint_Geometry_VecMatrLib_T3DPoint_Geometry_VecMatrLib_T3DPoint_"></a> T3DMatrix\(T3DPoint, T3DPoint, T3DPoint, T3DPoint\)

```csharp
public T3DMatrix(T3DPoint vT, T3DPoint vX, T3DPoint vY, T3DPoint vZ)
```

#### Parameters

`vT` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

`vX` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

`vY` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

`vZ` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

### <a id="Geometry_VecMatrLib_T3DMatrix__ctor_Geometry_VecMatrLib_T3DPoint_Geometry_VecMatrLib_T3DPoint_Geometry_VecMatrLib_T3DPoint_"></a> T3DMatrix\(T3DPoint, T3DPoint, T3DPoint\)

```csharp
public T3DMatrix(T3DPoint vT, T3DPoint vZ, T3DPoint vX)
```

#### Parameters

`vT` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

`vZ` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

`vX` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

### <a id="Geometry_VecMatrLib_T3DMatrix__ctor_Geometry_VecMatrLib_T3DPoint_Geometry_VecMatrLib_T3DPoint_"></a> T3DMatrix\(T3DPoint, T3DPoint\)

```csharp
public T3DMatrix(T3DPoint vT, T3DPoint vZ)
```

#### Parameters

`vT` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

`vZ` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

### <a id="Geometry_VecMatrLib_T3DMatrix__ctor_Geometry_VecMatrLib_T3DPoint_"></a> T3DMatrix\(T3DPoint\)

```csharp
public T3DMatrix(T3DPoint vT)
```

#### Parameters

`vT` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

### <a id="Geometry_VecMatrLib_T3DMatrix__ctor_Geometry_VecMatrLib_T3DPoint_Geometry_VecMatrLib_T3DPoint_System_Double_"></a> T3DMatrix\(T3DPoint, T3DPoint, double\)

```csharp
public T3DMatrix(T3DPoint vT, T3DPoint Axis, double Angle)
```

#### Parameters

`vT` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

`Axis` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

`Angle` [double](https://learn.microsoft.com/dotnet/api/system.double)

## Fields

### <a id="Geometry_VecMatrLib_T3DMatrix_A"></a> A

```csharp
public double A
```

#### Field Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="Geometry_VecMatrLib_T3DMatrix_B"></a> B

```csharp
public double B
```

#### Field Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="Geometry_VecMatrLib_T3DMatrix_C"></a> C

```csharp
public double C
```

#### Field Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="Geometry_VecMatrLib_T3DMatrix_D"></a> D

```csharp
public double D
```

#### Field Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="Geometry_VecMatrLib_T3DMatrix_Unit"></a> Unit

```csharp
public static T3DMatrix Unit
```

#### Field Value

 [T3DMatrix](Geometry.VecMatrLib.T3DMatrix.md)

### <a id="Geometry_VecMatrLib_T3DMatrix_Zero"></a> Zero

```csharp
public static T3DMatrix Zero
```

#### Field Value

 [T3DMatrix](Geometry.VecMatrLib.T3DMatrix.md)

### <a id="Geometry_VecMatrLib_T3DMatrix_vT"></a> vT

```csharp
public T3DPoint vT
```

#### Field Value

 [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

### <a id="Geometry_VecMatrLib_T3DMatrix_vX"></a> vX

```csharp
public T3DPoint vX
```

#### Field Value

 [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

### <a id="Geometry_VecMatrLib_T3DMatrix_vY"></a> vY

```csharp
public T3DPoint vY
```

#### Field Value

 [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

### <a id="Geometry_VecMatrLib_T3DMatrix_vZ"></a> vZ

```csharp
public T3DPoint vZ
```

#### Field Value

 [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

## Properties

### <a id="Geometry_VecMatrLib_T3DMatrix_Item_System_Int32_System_Int32_"></a> this\[int, int\]

```csharp
public double this[int row, int col] { get; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

## Methods

### <a id="Geometry_VecMatrLib_T3DMatrix_Equals_Geometry_VecMatrLib_T3DMatrix_"></a> Equals\(T3DMatrix\)

```csharp
public readonly bool Equals(T3DMatrix m)
```

#### Parameters

`m` [T3DMatrix](Geometry.VecMatrLib.T3DMatrix.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Geometry_VecMatrLib_T3DMatrix_Equals_Geometry_VecMatrLib_T3DMatrix_Geometry_VecMatrLib_T3DMatrix_"></a> Equals\(T3DMatrix, T3DMatrix\)

```csharp
public static bool Equals(T3DMatrix m1, T3DMatrix m2)
```

#### Parameters

`m1` [T3DMatrix](Geometry.VecMatrLib.T3DMatrix.md)

`m2` [T3DMatrix](Geometry.VecMatrLib.T3DMatrix.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Geometry_VecMatrLib_T3DMatrix_Equals_Geometry_VecMatrLib_T3DMatrix_Geometry_VecMatrLib_T3DMatrix_System_Double_"></a> Equals\(T3DMatrix, T3DMatrix, double\)

```csharp
public static bool Equals(T3DMatrix m1, T3DMatrix m2, double tolerance)
```

#### Parameters

`m1` [T3DMatrix](Geometry.VecMatrLib.T3DMatrix.md)

`m2` [T3DMatrix](Geometry.VecMatrLib.T3DMatrix.md)

`tolerance` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Geometry_VecMatrLib_T3DMatrix_FromAxisAngle_Geometry_VecMatrLib_T3DPoint_Geometry_VecMatrLib_T3DPoint_"></a> FromAxisAngle\(T3DPoint, T3DPoint\)

```csharp
public static T3DMatrix FromAxisAngle(T3DPoint vT, T3DPoint axis_x_angle)
```

#### Parameters

`vT` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

`axis_x_angle` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

#### Returns

 [T3DMatrix](Geometry.VecMatrLib.T3DMatrix.md)

### <a id="Geometry_VecMatrLib_T3DMatrix_GetLocalMatrix_Geometry_VecMatrLib_T3DMatrix_"></a> GetLocalMatrix\(T3DMatrix\)

```csharp
public T3DMatrix GetLocalMatrix(T3DMatrix M)
```

#### Parameters

`M` [T3DMatrix](Geometry.VecMatrLib.T3DMatrix.md)

#### Returns

 [T3DMatrix](Geometry.VecMatrLib.T3DMatrix.md)

### <a id="Geometry_VecMatrLib_T3DMatrix_GetLocalPoint_Geometry_VecMatrLib_T3DPoint_"></a> GetLocalPoint\(T3DPoint\)

```csharp
public T3DPoint GetLocalPoint(T3DPoint p)
```

#### Parameters

`p` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

#### Returns

 [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

### <a id="Geometry_VecMatrLib_T3DMatrix_GetLocalVector_Geometry_VecMatrLib_T3DPoint_"></a> GetLocalVector\(T3DPoint\)

```csharp
public T3DPoint GetLocalVector(T3DPoint v)
```

#### Parameters

`v` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

#### Returns

 [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

### <a id="Geometry_VecMatrLib_T3DMatrix_GetOrt_System_Int32_"></a> GetOrt\(int\)

```csharp
public T3DPoint GetOrt(int index)
```

#### Parameters

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

### <a id="Geometry_VecMatrLib_T3DMatrix_InverseMatrix"></a> InverseMatrix\(\)

```csharp
public T3DMatrix InverseMatrix()
```

#### Returns

 [T3DMatrix](Geometry.VecMatrLib.T3DMatrix.md)

### <a id="Geometry_VecMatrLib_T3DMatrix_MakeRotMatrix_System_Double_System_Int32_Geometry_VecMatrLib_T3DPoint_"></a> MakeRotMatrix\(double, int, T3DPoint\)

```csharp
public static T3DMatrix MakeRotMatrix(double ang, int axis, T3DPoint center)
```

#### Parameters

`ang` [double](https://learn.microsoft.com/dotnet/api/system.double)

`axis` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`center` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

#### Returns

 [T3DMatrix](Geometry.VecMatrLib.T3DMatrix.md)

### <a id="Geometry_VecMatrLib_T3DMatrix_MakeRotMatrix_System_Double_Geometry_VecMatrLib_T3DPoint_Geometry_VecMatrLib_T3DPoint_"></a> MakeRotMatrix\(double, T3DPoint, T3DPoint\)

```csharp
public static T3DMatrix MakeRotMatrix(double ang, T3DPoint normal, T3DPoint center)
```

#### Parameters

`ang` [double](https://learn.microsoft.com/dotnet/api/system.double)

`normal` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

`center` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

#### Returns

 [T3DMatrix](Geometry.VecMatrLib.T3DMatrix.md)

### <a id="Geometry_VecMatrLib_T3DMatrix_MakeShiftMatrix_Geometry_VecMatrLib_T3DPoint_"></a> MakeShiftMatrix\(T3DPoint\)

```csharp
public static T3DMatrix MakeShiftMatrix(T3DPoint shift)
```

#### Parameters

`shift` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

#### Returns

 [T3DMatrix](Geometry.VecMatrLib.T3DMatrix.md)

### <a id="Geometry_VecMatrLib_T3DMatrix_Refine_Geometry_VecMatrLib_T3DMatrix_System_Double_"></a> Refine\(T3DMatrix, double\)

```csharp
public static T3DMatrix Refine(T3DMatrix M, double tolerance)
```

#### Parameters

`M` [T3DMatrix](Geometry.VecMatrLib.T3DMatrix.md)

`tolerance` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [T3DMatrix](Geometry.VecMatrLib.T3DMatrix.md)

### <a id="Geometry_VecMatrLib_T3DMatrix_Refine_Geometry_VecMatrLib_T3DMatrix_"></a> Refine\(T3DMatrix\)

```csharp
public static T3DMatrix Refine(T3DMatrix M)
```

#### Parameters

`M` [T3DMatrix](Geometry.VecMatrLib.T3DMatrix.md)

#### Returns

 [T3DMatrix](Geometry.VecMatrLib.T3DMatrix.md)

### <a id="Geometry_VecMatrLib_T3DMatrix_SLerp_Geometry_VecMatrLib_T3DMatrix_Geometry_VecMatrLib_T3DMatrix_System_Double_"></a> SLerp\(T3DMatrix, T3DMatrix, double\)

```csharp
public static T3DMatrix SLerp(T3DMatrix a, T3DMatrix b, double t)
```

#### Parameters

`a` [T3DMatrix](Geometry.VecMatrLib.T3DMatrix.md)

`b` [T3DMatrix](Geometry.VecMatrLib.T3DMatrix.md)

`t` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [T3DMatrix](Geometry.VecMatrLib.T3DMatrix.md)

### <a id="Geometry_VecMatrLib_T3DMatrix_ToAxisAngle_Geometry_VecMatrLib_T3DPoint__Geometry_VecMatrLib_T3DPoint__System_Double__"></a> ToAxisAngle\(out T3DPoint, out T3DPoint, out double\)

```csharp
public void ToAxisAngle(out T3DPoint vT, out T3DPoint Axis, out double Angle)
```

#### Parameters

`vT` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

`Axis` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

`Angle` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="Geometry_VecMatrLib_T3DMatrix_ToString"></a> ToString\(\)

```csharp
public override string ToString()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="Geometry_VecMatrLib_T3DMatrix_TransformMatrix_Geometry_VecMatrLib_T3DMatrix_"></a> TransformMatrix\(T3DMatrix\)

```csharp
public T3DMatrix TransformMatrix(T3DMatrix M)
```

#### Parameters

`M` [T3DMatrix](Geometry.VecMatrLib.T3DMatrix.md)

#### Returns

 [T3DMatrix](Geometry.VecMatrLib.T3DMatrix.md)

### <a id="Geometry_VecMatrLib_T3DMatrix_TransformPoint_Geometry_VecMatrLib_T3DPoint_"></a> TransformPoint\(T3DPoint\)

```csharp
public T3DPoint TransformPoint(T3DPoint p)
```

#### Parameters

`p` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

#### Returns

 [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

### <a id="Geometry_VecMatrLib_T3DMatrix_TransformVector_Geometry_VecMatrLib_T3DPoint_"></a> TransformVector\(T3DPoint\)

```csharp
public T3DPoint TransformVector(T3DPoint v)
```

#### Parameters

`v` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

#### Returns

 [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

## Operators

### <a id="Geometry_VecMatrLib_T3DMatrix_op_Implicit_Geometry_VecMatrLib_T3DMatrix__STTypes_TST3DMatrix"></a> implicit operator TST3DMatrix\(T3DMatrix\)

```csharp
public static implicit operator TST3DMatrix(T3DMatrix value)
```

#### Parameters

`value` [T3DMatrix](Geometry.VecMatrLib.T3DMatrix.md)

#### Returns

 [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="Geometry_VecMatrLib_T3DMatrix_op_Implicit_STTypes_TST3DMatrix__Geometry_VecMatrLib_T3DMatrix"></a> implicit operator T3DMatrix\(TST3DMatrix\)

```csharp
public static implicit operator T3DMatrix(TST3DMatrix value)
```

#### Parameters

`value` [TST3DMatrix](STTypes.TST3DMatrix.md)

#### Returns

 [T3DMatrix](Geometry.VecMatrLib.T3DMatrix.md)

### <a id="Geometry_VecMatrLib_T3DMatrix_op_Multiply_Geometry_VecMatrLib_T3DMatrix_Geometry_VecMatrLib_T3DMatrix_"></a> operator \*\(T3DMatrix, T3DMatrix\)

```csharp
public static T3DMatrix operator *(T3DMatrix m1, T3DMatrix m2)
```

#### Parameters

`m1` [T3DMatrix](Geometry.VecMatrLib.T3DMatrix.md)

`m2` [T3DMatrix](Geometry.VecMatrLib.T3DMatrix.md)

#### Returns

 [T3DMatrix](Geometry.VecMatrLib.T3DMatrix.md)

