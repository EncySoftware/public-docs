# <a id="CAMAPI_DotnetHelper_CoordinateSystemHelper"></a> Class CoordinateSystemHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiCoordinateSystem](CAMAPI.CoordinateSystem.ICamApiCoordinateSystem.md)

```csharp
public static class CoordinateSystemHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[CoordinateSystemHelper](CAMAPI.DotnetHelper.CoordinateSystemHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_CoordinateSystemHelper_Color_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CoordinateSystem_ICamApiCoordinateSystem__"></a> Color\(ComWrapper<ICamApiCoordinateSystem\>\)

Color of coordinate system

```csharp
public static int Color(this ComWrapper<ICamApiCoordinateSystem> csCom)
```

#### Parameters

`csCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCoordinateSystem](CAMAPI.CoordinateSystem.ICamApiCoordinateSystem.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_CoordinateSystemHelper_Matrix_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CoordinateSystem_ICamApiCoordinateSystem__"></a> Matrix\(ComWrapper<ICamApiCoordinateSystem\>\)

Matrix of coordinate system relative to global coordinate system

```csharp
public static TST3DMatrix Matrix(this ComWrapper<ICamApiCoordinateSystem> csCom)
```

#### Parameters

`csCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCoordinateSystem](CAMAPI.CoordinateSystem.ICamApiCoordinateSystem.md)\>

#### Returns

 [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMAPI_DotnetHelper_CoordinateSystemHelper_Name_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CoordinateSystem_ICamApiCoordinateSystem__"></a> Name\(ComWrapper<ICamApiCoordinateSystem\>\)

Unique name of coordinate system

```csharp
public static string Name(this ComWrapper<ICamApiCoordinateSystem> csCom)
```

#### Parameters

`csCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCoordinateSystem](CAMAPI.CoordinateSystem.ICamApiCoordinateSystem.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_CoordinateSystemHelper_Parent_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CoordinateSystem_ICamApiCoordinateSystem__"></a> Parent\(ComWrapper<ICamApiCoordinateSystem\>\)

Parent coordinate system (null for global)

```csharp
public static ComWrapper<ICamApiCoordinateSystem> Parent(this ComWrapper<ICamApiCoordinateSystem> csCom)
```

#### Parameters

`csCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCoordinateSystem](CAMAPI.CoordinateSystem.ICamApiCoordinateSystem.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCoordinateSystem](CAMAPI.CoordinateSystem.ICamApiCoordinateSystem.md)\>

### <a id="CAMAPI_DotnetHelper_CoordinateSystemHelper_SetColor_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CoordinateSystem_ICamApiCoordinateSystem__System_Int32_"></a> SetColor\(ComWrapper<ICamApiCoordinateSystem\>, int\)

Set color of coordinate system

```csharp
public static void SetColor(this ComWrapper<ICamApiCoordinateSystem> csCom, int value)
```

#### Parameters

`csCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCoordinateSystem](CAMAPI.CoordinateSystem.ICamApiCoordinateSystem.md)\>

`value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_CoordinateSystemHelper_SetMatrix_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CoordinateSystem_ICamApiCoordinateSystem__STTypes_TST3DMatrix_"></a> SetMatrix\(ComWrapper<ICamApiCoordinateSystem\>, TST3DMatrix\)

Set matrix of coordinate system relative to global coordinate system

```csharp
public static void SetMatrix(this ComWrapper<ICamApiCoordinateSystem> csCom, TST3DMatrix value)
```

#### Parameters

`csCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCoordinateSystem](CAMAPI.CoordinateSystem.ICamApiCoordinateSystem.md)\>

`value` [TST3DMatrix](STTypes.TST3DMatrix.md)

