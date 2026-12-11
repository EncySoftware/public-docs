# <a id="CAMIPC_DotnetHelper_EdgeHelper"></a> Class EdgeHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper functions for [ICamIpcEdge](CAMIPC.SurfaceTypes.ICamIpcEdge.md)

```csharp
public static class EdgeHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[EdgeHelper](CAMIPC.DotnetHelper.EdgeHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_EdgeHelper_EndPoint_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_SurfaceTypes_ICamIpcEdge__"></a> EndPoint\(ComWrapper<ICamIpcEdge\>\)

End point of the edge in model space

```csharp
public static TST3DPoint EndPoint(this ComWrapper<ICamIpcEdge> edgeCom)
```

#### Parameters

`edgeCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcEdge](CAMIPC.SurfaceTypes.ICamIpcEdge.md)\>

#### Returns

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMIPC_DotnetHelper_EdgeHelper_Length_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_SurfaceTypes_ICamIpcEdge__"></a> Length\(ComWrapper<ICamIpcEdge\>\)

Straight-line distance between the edge endpoints

```csharp
public static double Length(this ComWrapper<ICamIpcEdge> edgeCom)
```

#### Parameters

`edgeCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcEdge](CAMIPC.SurfaceTypes.ICamIpcEdge.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_EdgeHelper_StartPoint_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_SurfaceTypes_ICamIpcEdge__"></a> StartPoint\(ComWrapper<ICamIpcEdge\>\)

Start point of the edge in model space

```csharp
public static TST3DPoint StartPoint(this ComWrapper<ICamIpcEdge> edgeCom)
```

#### Parameters

`edgeCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcEdge](CAMIPC.SurfaceTypes.ICamIpcEdge.md)\>

#### Returns

 [TST3DPoint](STTypes.TST3DPoint.md)

