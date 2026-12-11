# <a id="CAMAPI_DotnetHelper_MatrixHelper"></a> Class MatrixHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [TST3DMatrix](STTypes.TST3DMatrix.md) taken as a coordinate system: vX, vY and vZ are
its axes and vT is its origin, all given in the outer coordinate system

```csharp
public static class MatrixHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[MatrixHelper](CAMAPI.DotnetHelper.MatrixHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_MatrixHelper_Identity"></a> Identity\(\)

Matrix of the coordinate system that coincides with the outer one

```csharp
public static TST3DMatrix Identity()
```

#### Returns

 [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMAPI_DotnetHelper_MatrixHelper_Inverted_STTypes_TST3DMatrix_"></a> Inverted\(TST3DMatrix\)

Matrix of the opposite conversion: it takes a point of the outer coordinate system to the
coordinate system of this matrix

```csharp
public static TST3DMatrix Inverted(this TST3DMatrix matrix)
```

#### Parameters

`matrix` [TST3DMatrix](STTypes.TST3DMatrix.md)

#### Returns

 [TST3DMatrix](STTypes.TST3DMatrix.md)

#### Exceptions

 [InvalidOperationException](https://learn.microsoft.com/dotnet/api/system.invalidoperationexception)

The axes of the matrix lie in one plane

### <a id="CAMAPI_DotnetHelper_MatrixHelper_IsIdentity_STTypes_TST3DMatrix_"></a> IsIdentity\(TST3DMatrix\)

Whether the coordinate system of the matrix coincides with the outer one

```csharp
public static bool IsIdentity(this TST3DMatrix matrix)
```

#### Parameters

`matrix` [TST3DMatrix](STTypes.TST3DMatrix.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_MatrixHelper_TransformPoint_STTypes_TST3DMatrix_STTypes_TST3DPoint_"></a> TransformPoint\(TST3DMatrix, TST3DPoint\)

Point given in the coordinate system of the matrix, expressed in the outer coordinate system

```csharp
public static TST3DPoint TransformPoint(this TST3DMatrix matrix, TST3DPoint point)
```

#### Parameters

`matrix` [TST3DMatrix](STTypes.TST3DMatrix.md)

`point` [TST3DPoint](STTypes.TST3DPoint.md)

#### Returns

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_DotnetHelper_MatrixHelper_TransformVector_STTypes_TST3DMatrix_STTypes_TST3DPoint_"></a> TransformVector\(TST3DMatrix, TST3DPoint\)

Direction given in the coordinate system of the matrix, expressed in the outer coordinate
system. The origin of the matrix does not take part

```csharp
public static TST3DPoint TransformVector(this TST3DMatrix matrix, TST3DPoint vector)
```

#### Parameters

`matrix` [TST3DMatrix](STTypes.TST3DMatrix.md)

`vector` [TST3DPoint](STTypes.TST3DPoint.md)

#### Returns

 [TST3DPoint](STTypes.TST3DPoint.md)

