# <a id="CAMAPI_DotnetHelper_EdgeHelper"></a> Class EdgeHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiEdge](CAMAPI.SurfaceTypes.ICamApiEdge.md)

```csharp
public static class EdgeHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[EdgeHelper](CAMAPI.DotnetHelper.EdgeHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_EdgeHelper_EndPoint_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_SurfaceTypes_ICamApiEdge__"></a> EndPoint\(ComWrapper<ICamApiEdge\>\)

End point of the edge in model space

```csharp
public static TST3DPoint EndPoint(this ComWrapper<ICamApiEdge> edgeCom)
```

#### Parameters

`edgeCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiEdge](CAMAPI.SurfaceTypes.ICamApiEdge.md)\>

#### Returns

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_DotnetHelper_EdgeHelper_Length_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_SurfaceTypes_ICamApiEdge__"></a> Length\(ComWrapper<ICamApiEdge\>\)

Straight-line distance between the edge endpoints

```csharp
public static double Length(this ComWrapper<ICamApiEdge> edgeCom)
```

#### Parameters

`edgeCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiEdge](CAMAPI.SurfaceTypes.ICamApiEdge.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_EdgeHelper_StartPoint_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_SurfaceTypes_ICamApiEdge__"></a> StartPoint\(ComWrapper<ICamApiEdge\>\)

Start point of the edge in model space

```csharp
public static TST3DPoint StartPoint(this ComWrapper<ICamApiEdge> edgeCom)
```

#### Parameters

`edgeCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiEdge](CAMAPI.SurfaceTypes.ICamApiEdge.md)\>

#### Returns

 [TST3DPoint](STTypes.TST3DPoint.md)

