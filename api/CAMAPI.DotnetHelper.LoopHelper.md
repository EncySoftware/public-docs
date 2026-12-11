# <a id="CAMAPI_DotnetHelper_LoopHelper"></a> Class LoopHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiLoop](CAMAPI.SurfaceTypes.ICamApiLoop.md)

```csharp
public static class LoopHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[LoopHelper](CAMAPI.DotnetHelper.LoopHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_LoopHelper_CoEdges_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_SurfaceTypes_ICamApiLoop__"></a> CoEdges\(ComWrapper<ICamApiLoop\>\)

Get iterator for co-edges, making up this loop

```csharp
public static ComWrapper<ICamApiCoEdgeIterator> CoEdges(this ComWrapper<ICamApiLoop> loopCom)
```

#### Parameters

`loopCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiLoop](CAMAPI.SurfaceTypes.ICamApiLoop.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCoEdgeIterator](CAMAPI.SurfaceTypes.ICamApiCoEdgeIterator.md)\>

### <a id="CAMAPI_DotnetHelper_LoopHelper_EnumerateCoEdges_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_SurfaceTypes_ICamApiLoop__"></a> EnumerateCoEdges\(ComWrapper<ICamApiLoop\>\)

List all co-edges of the loop

```csharp
public static IEnumerable<ComWrapper<ICamApiCoEdge>> EnumerateCoEdges(this ComWrapper<ICamApiLoop> loopCom)
```

#### Parameters

`loopCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiLoop](CAMAPI.SurfaceTypes.ICamApiLoop.md)\>

#### Returns

 [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCoEdge](CAMAPI.SurfaceTypes.ICamApiCoEdge.md)\>\>

### <a id="CAMAPI_DotnetHelper_LoopHelper_GetNext_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_SurfaceTypes_ICamApiLoop__"></a> GetNext\(ComWrapper<ICamApiLoop\>\)

```csharp
public static ComWrapper<ICamApiLoop> GetNext(this ComWrapper<ICamApiLoop> loopCom)
```

#### Parameters

`loopCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiLoop](CAMAPI.SurfaceTypes.ICamApiLoop.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiLoop](CAMAPI.SurfaceTypes.ICamApiLoop.md)\>

### <a id="CAMAPI_DotnetHelper_LoopHelper_GetNurbsForm_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_SurfaceTypes_ICamApiLoop__System_Boolean_"></a> GetNurbsForm\(ComWrapper<ICamApiLoop\>, bool\)

```csharp
public static ComWrapper<ICamApiAbstractNurbsCurve> GetNurbsForm(this ComWrapper<ICamApiLoop> loopCom, bool needUVCurve)
```

#### Parameters

`loopCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiLoop](CAMAPI.SurfaceTypes.ICamApiLoop.md)\>

`needUVCurve` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiAbstractNurbsCurve](CAMAPI.CurveTypes.ICamApiAbstractNurbsCurve.md)\>

### <a id="CAMAPI_DotnetHelper_LoopHelper_IsOuter_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_SurfaceTypes_ICamApiLoop__"></a> IsOuter\(ComWrapper<ICamApiLoop\>\)

```csharp
public static bool IsOuter(this ComWrapper<ICamApiLoop> loopCom)
```

#### Parameters

`loopCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiLoop](CAMAPI.SurfaceTypes.ICamApiLoop.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

