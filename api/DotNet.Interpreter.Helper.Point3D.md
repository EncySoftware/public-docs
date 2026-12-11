# <a id="DotNet_Interpreter_Helper_Point3D"></a> Struct Point3D

Namespace: [DotNet.Interpreter.Helper](DotNet.Interpreter.Helper.md)  
Assembly: DotNet.Interpreter.Helper.dll  

Structure representing a point in 3D space with X, Y, and Z coordinates.
Provides an indexer for accessing coordinates by indices 1, 2, and 3.
Implements overloaded arithmetic operators and implicit conversions.

```csharp
public struct Point3D : IEquatable<Point3D>
```

#### Implements

[IEquatable<Point3D\>](https://learn.microsoft.com/dotnet/api/system.iequatable\-1)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Constructors

### <a id="DotNet_Interpreter_Helper_Point3D__ctor_System_Double_System_Double_System_Double_"></a> Point3D\(double, double, double\)

Structure representing a point in 3D space with X, Y, and Z coordinates.
Provides an indexer for accessing coordinates by indices 1, 2, and 3.
Implements overloaded arithmetic operators and implicit conversions.

```csharp
public Point3D(double x, double y, double z)
```

#### Parameters

`x` [double](https://learn.microsoft.com/dotnet/api/system.double)

`y` [double](https://learn.microsoft.com/dotnet/api/system.double)

`z` [double](https://learn.microsoft.com/dotnet/api/system.double)

## Properties

### <a id="DotNet_Interpreter_Helper_Point3D_X"></a> X

X coordinate.

```csharp
public double X { readonly get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="DotNet_Interpreter_Helper_Point3D_Y"></a> Y

Y coordinate.

```csharp
public double Y { readonly get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="DotNet_Interpreter_Helper_Point3D_Z"></a> Z

Z coordinate.

```csharp
public double Z { readonly get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="DotNet_Interpreter_Helper_Point3D_Zero"></a> Zero

Returns a point (vector) with zero coordinates.

```csharp
public static Point3D Zero { get; }
```

#### Property Value

 [Point3D](DotNet.Interpreter.Helper.Point3D.md)

### <a id="DotNet_Interpreter_Helper_Point3D_Item_System_Int32_"></a> this\[int\]

Indexer for accessing coordinates by index (1 - X, 2 - Y, 3 - Z).

```csharp
public double this[int index] { readonly get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Exceptions

 [ArgumentOutOfRangeException](https://learn.microsoft.com/dotnet/api/system.argumentoutofrangeexception)

If <code class="paramref">index</code> is not 1, 2, or 3.

## Methods

### <a id="DotNet_Interpreter_Helper_Point3D_Equals_System_Object_"></a> Equals\(object\)

Checks equality of this point with another object

```csharp
public override readonly bool Equals(object obj)
```

#### Parameters

`obj` [object](https://learn.microsoft.com/dotnet/api/system.object)

Object to compare

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

<code>True</code> if objects are equal, otherwise <code>false</code>.

### <a id="DotNet_Interpreter_Helper_Point3D_Equals_DotNet_Interpreter_Helper_Point3D_"></a> Equals\(Point3D\)

Compares the current point with another point for equality.

```csharp
public readonly bool Equals(Point3D point)
```

#### Parameters

`point` [Point3D](DotNet.Interpreter.Helper.Point3D.md)

Point to compare.

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

<code>True</code> if the points' coordinates are equal, otherwise <code>false</code>.

### <a id="DotNet_Interpreter_Helper_Point3D_GetHashCode"></a> GetHashCode\(\)

Creates a hash code for the point based on its coordinates

```csharp
public override readonly int GetHashCode()
```

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="DotNet_Interpreter_Helper_Point3D_ToString"></a> ToString\(\)

Returns a string representation of the point in format "(X, Y, Z)"

```csharp
public override readonly string ToString()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

## Operators

### <a id="DotNet_Interpreter_Helper_Point3D_op_Addition_DotNet_Interpreter_Helper_Point3D_DotNet_Interpreter_Helper_Point3D_"></a> operator \+\(Point3D, Point3D\)

Overloads addition operator for two points (vectors).

```csharp
public static Point3D operator +(Point3D a, Point3D b)
```

#### Parameters

`a` [Point3D](DotNet.Interpreter.Helper.Point3D.md)

First point.

`b` [Point3D](DotNet.Interpreter.Helper.Point3D.md)

Second point.

#### Returns

 [Point3D](DotNet.Interpreter.Helper.Point3D.md)

New point resulting from coordinate addition.

### <a id="DotNet_Interpreter_Helper_Point3D_op_Equality_DotNet_Interpreter_Helper_Point3D_DotNet_Interpreter_Helper_Point3D_"></a> operator ==\(Point3D, Point3D\)

Overloads equality operator for two points.

```csharp
public static bool operator ==(Point3D a, Point3D b)
```

#### Parameters

`a` [Point3D](DotNet.Interpreter.Helper.Point3D.md)

First point.

`b` [Point3D](DotNet.Interpreter.Helper.Point3D.md)

Second point.

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

<code>True</code> if points' coordinates are equal, otherwise <code>false</code>.

### <a id="DotNet_Interpreter_Helper_Point3D_op_Implicit_STNCInterpreter_TNC3DPoint__DotNet_Interpreter_Helper_Point3D"></a> implicit operator Point3D\(TNC3DPoint\)

Implicit conversion from [TNC3DPoint](STNCInterpreter.TNC3DPoint.md) to [Point3D](DotNet.Interpreter.Helper.Point3D.md).

```csharp
public static implicit operator Point3D(TNC3DPoint point)
```

#### Parameters

`point` [TNC3DPoint](STNCInterpreter.TNC3DPoint.md)

The [TNC3DPoint](STNCInterpreter.TNC3DPoint.md) object to convert.

#### Returns

 [Point3D](DotNet.Interpreter.Helper.Point3D.md)

New [Point3D](DotNet.Interpreter.Helper.Point3D.md) object with corresponding coordinates.

### <a id="DotNet_Interpreter_Helper_Point3D_op_Implicit_DotNet_Interpreter_Helper_Point3D__STNCInterpreter_TNC3DPoint"></a> implicit operator TNC3DPoint\(Point3D\)

Implicit conversion from [Point3D](DotNet.Interpreter.Helper.Point3D.md) to [TNC3DPoint](STNCInterpreter.TNC3DPoint.md).

```csharp
public static implicit operator TNC3DPoint(Point3D point)
```

#### Parameters

`point` [Point3D](DotNet.Interpreter.Helper.Point3D.md)

The [Point3D](DotNet.Interpreter.Helper.Point3D.md) object to convert.

#### Returns

 [TNC3DPoint](STNCInterpreter.TNC3DPoint.md)

New [TNC3DPoint](STNCInterpreter.TNC3DPoint.md) object with corresponding coordinates.

### <a id="DotNet_Interpreter_Helper_Point3D_op_Inequality_DotNet_Interpreter_Helper_Point3D_DotNet_Interpreter_Helper_Point3D_"></a> operator \!=\(Point3D, Point3D\)

Overloads inequality operator for two points.

```csharp
public static bool operator !=(Point3D a, Point3D b)
```

#### Parameters

`a` [Point3D](DotNet.Interpreter.Helper.Point3D.md)

First point.

`b` [Point3D](DotNet.Interpreter.Helper.Point3D.md)

Second point.

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

<code>True</code> if at least one coordinate differs, otherwise <code>false</code>.

### <a id="DotNet_Interpreter_Helper_Point3D_op_Multiply_DotNet_Interpreter_Helper_Point3D_System_Double_"></a> operator \*\(Point3D, double\)

Overloads multiplication operator for a point by a scalar.

```csharp
public static Point3D operator *(Point3D point, double scalar)
```

#### Parameters

`point` [Point3D](DotNet.Interpreter.Helper.Point3D.md)

Original point.

`scalar` [double](https://learn.microsoft.com/dotnet/api/system.double)

Scalar value.

#### Returns

 [Point3D](DotNet.Interpreter.Helper.Point3D.md)

New point with coordinates multiplied by the scalar.

### <a id="DotNet_Interpreter_Helper_Point3D_op_Multiply_System_Double_DotNet_Interpreter_Helper_Point3D_"></a> operator \*\(double, Point3D\)

Overloads multiplication operator for a scalar by a point.

```csharp
public static Point3D operator *(double scalar, Point3D point)
```

#### Parameters

`scalar` [double](https://learn.microsoft.com/dotnet/api/system.double)

Scalar value.

`point` [Point3D](DotNet.Interpreter.Helper.Point3D.md)

Original point.

#### Returns

 [Point3D](DotNet.Interpreter.Helper.Point3D.md)

New point with coordinates multiplied by the scalar.

### <a id="DotNet_Interpreter_Helper_Point3D_op_Subtraction_DotNet_Interpreter_Helper_Point3D_DotNet_Interpreter_Helper_Point3D_"></a> operator \-\(Point3D, Point3D\)

Overloads subtraction operator for two points (vectors).

```csharp
public static Point3D operator -(Point3D a, Point3D b)
```

#### Parameters

`a` [Point3D](DotNet.Interpreter.Helper.Point3D.md)

First point.

`b` [Point3D](DotNet.Interpreter.Helper.Point3D.md)

Second point.

#### Returns

 [Point3D](DotNet.Interpreter.Helper.Point3D.md)

New point resulting from coordinate subtraction.

