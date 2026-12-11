# <a id="Geometry_VecMatrLib_TRotationsConverter"></a> Class TRotationsConverter

Namespace: [Geometry.VecMatrLib](Geometry.VecMatrLib.md)  
Assembly: Geometry.VecMatrLib.dll  

```csharp
public class TRotationsConverter
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[TRotationsConverter](Geometry.VecMatrLib.TRotationsConverter.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Constructors

### <a id="Geometry_VecMatrLib_TRotationsConverter__ctor"></a> TRotationsConverter\(\)

```csharp
public TRotationsConverter()
```

## Methods

### <a id="Geometry_VecMatrLib_TRotationsConverter_ConvertLocation_Geometry_VecMatrLib_TLocation_Geometry_VecMatrLib_TComplexRotationConvention_Geometry_VecMatrLib_TComplexRotationConvention_"></a> ConvertLocation\(TLocation, TComplexRotationConvention, TComplexRotationConvention\)

```csharp
public static TLocation ConvertLocation(TLocation location, TComplexRotationConvention sourceConvention, TComplexRotationConvention targetConvention)
```

#### Parameters

`location` [TLocation](Geometry.VecMatrLib.TLocation.md)

`sourceConvention` [TComplexRotationConvention](Geometry.VecMatrLib.TComplexRotationConvention.md)

`targetConvention` [TComplexRotationConvention](Geometry.VecMatrLib.TComplexRotationConvention.md)

#### Returns

 [TLocation](Geometry.VecMatrLib.TLocation.md)

### <a id="Geometry_VecMatrLib_TRotationsConverter_LocationToMatrix_Geometry_VecMatrLib_TLocation_Geometry_VecMatrLib_TComplexRotationConvention_"></a> LocationToMatrix\(TLocation, TComplexRotationConvention\)

```csharp
public static T3DMatrix LocationToMatrix(TLocation location, TComplexRotationConvention convention)
```

#### Parameters

`location` [TLocation](Geometry.VecMatrLib.TLocation.md)

`convention` [TComplexRotationConvention](Geometry.VecMatrLib.TComplexRotationConvention.md)

#### Returns

 [T3DMatrix](Geometry.VecMatrLib.T3DMatrix.md)

### <a id="Geometry_VecMatrLib_TRotationsConverter_MatrixToLocation_Geometry_VecMatrLib_T3DMatrix_Geometry_VecMatrLib_TComplexRotationConvention_"></a> MatrixToLocation\(T3DMatrix, TComplexRotationConvention\)

```csharp
public static TLocation MatrixToLocation(T3DMatrix matrix, TComplexRotationConvention convention)
```

#### Parameters

`matrix` [T3DMatrix](Geometry.VecMatrLib.T3DMatrix.md)

`convention` [TComplexRotationConvention](Geometry.VecMatrLib.TComplexRotationConvention.md)

#### Returns

 [TLocation](Geometry.VecMatrLib.TLocation.md)

