# <a id="CAMAPI_DotnetHelper_ViewCubeHelper"></a> Class ViewCubeHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiViewCube](CAMAPI.ViewCube.ICamApiViewCube.md)

```csharp
public static class ViewCubeHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ViewCubeHelper](CAMAPI.DotnetHelper.ViewCubeHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_ViewCubeHelper_GetVisible_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewCube_ICamApiViewCube__"></a> GetVisible\(ComWrapper<ICamApiViewCube\>\)

View cube visibility in the view port

```csharp
public static bool GetVisible(this ComWrapper<ICamApiViewCube> viewCubeCom)
```

#### Parameters

`viewCubeCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiViewCube](CAMAPI.ViewCube.ICamApiViewCube.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_ViewCubeHelper_Rotate_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewCube_ICamApiViewCube__CAMAPI_ViewCube_TViewCubeRotateMode_"></a> Rotate\(ComWrapper<ICamApiViewCube\>, TViewCubeRotateMode\)

Rotate view cube

```csharp
public static void Rotate(this ComWrapper<ICamApiViewCube> viewCubeCom, TViewCubeRotateMode mode)
```

#### Parameters

`viewCubeCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiViewCube](CAMAPI.ViewCube.ICamApiViewCube.md)\>

`mode` [TViewCubeRotateMode](CAMAPI.ViewCube.TViewCubeRotateMode.md)

### <a id="CAMAPI_DotnetHelper_ViewCubeHelper_SetVisible_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewCube_ICamApiViewCube__System_Boolean_"></a> SetVisible\(ComWrapper<ICamApiViewCube\>, bool\)

View cube visibility in the view port

```csharp
public static void SetVisible(this ComWrapper<ICamApiViewCube> viewCubeCom, bool value)
```

#### Parameters

`viewCubeCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiViewCube](CAMAPI.ViewCube.ICamApiViewCube.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

