# <a id="CAMAPI_DotnetHelper_McdTreeHelper"></a> Class McdTreeHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiMcdTree](CAMAPI.TechOperation.ICamApiMcdTree.md)

```csharp
public static class McdTreeHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[McdTreeHelper](CAMAPI.DotnetHelper.McdTreeHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_McdTreeHelper_GetNodes_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiMcdTree__"></a> GetNodes\(ComWrapper<ICamApiMcdTree\>\)

Returns a depth-first iterator over the nodes of this tree, positioned at the root.

```csharp
public static ComWrapper<ICamApiMcdNodeIterator> GetNodes(this ComWrapper<ICamApiMcdTree> treeCom)
```

#### Parameters

`treeCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMcdTree](CAMAPI.TechOperation.ICamApiMcdTree.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMcdNodeIterator](CAMAPI.TechOperation.ICamApiMcdNodeIterator.md)\>

