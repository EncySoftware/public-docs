# <a id="CAMIPC_DotnetHelper_McdTreeHelper"></a> Class McdTreeHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcMcdTree](CAMIPC.TechOperation.ICamIpcMcdTree.md)

```csharp
public static class McdTreeHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[McdTreeHelper](CAMIPC.DotnetHelper.McdTreeHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_McdTreeHelper_GetNodes_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_TechOperation_ICamIpcMcdTree__"></a> GetNodes\(ComWrapper<ICamIpcMcdTree\>\)

Returns a depth-first iterator over the nodes of this tree, positioned at the root.

```csharp
public static ComWrapper<ICamIpcMcdNodeIterator> GetNodes(this ComWrapper<ICamIpcMcdTree> treeCom)
```

#### Parameters

`treeCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMcdTree](CAMIPC.TechOperation.ICamIpcMcdTree.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMcdNodeIterator](CAMIPC.TechOperation.ICamIpcMcdNodeIterator.md)\>

