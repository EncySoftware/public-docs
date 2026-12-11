# <a id="CAMIPC_DotnetHelper_LoopHelper"></a> Class LoopHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper functions for [ICamIpcLoop](CAMIPC.SurfaceTypes.ICamIpcLoop.md)

```csharp
public static class LoopHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[LoopHelper](CAMIPC.DotnetHelper.LoopHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_LoopHelper_GetCoEdges_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_SurfaceTypes_ICamIpcLoop__"></a> GetCoEdges\(ComWrapper<ICamIpcLoop\>\)

List all co-edges of the loop

```csharp
public static IEnumerable<ComWrapper<ICamIpcCoEdge>> GetCoEdges(this ComWrapper<ICamIpcLoop> loopCom)
```

#### Parameters

`loopCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcLoop](CAMIPC.SurfaceTypes.ICamIpcLoop.md)\>

#### Returns

 [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcCoEdge](CAMIPC.SurfaceTypes.ICamIpcCoEdge.md)\>\>

