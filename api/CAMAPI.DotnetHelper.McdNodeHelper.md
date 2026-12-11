# <a id="CAMAPI_DotnetHelper_McdNodeHelper"></a> Class McdNodeHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiMcdNode](CAMAPI.TechOperation.ICamApiMcdNode.md)

```csharp
public static class McdNodeHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[McdNodeHelper](CAMAPI.DotnetHelper.McdNodeHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_McdNodeHelper_Caption_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiMcdNode__"></a> Caption\(ComWrapper<ICamApiMcdNode\>\)

Caption of the node as shown in the simulation tree.

```csharp
public static string Caption(this ComWrapper<ICamApiMcdNode> nodeCom)
```

#### Parameters

`nodeCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMcdNode](CAMAPI.TechOperation.ICamApiMcdNode.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_McdNodeHelper_Info_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiMcdNode__"></a> Info\(ComWrapper<ICamApiMcdNode\>\)

Additional human-readable info specific to the node type — for example,
the last point coordinates of a GOTO command, or the parameters of a
CIRCLE/CYCLE/PPRINT command. Empty for nodes that have no extra info.

```csharp
public static string Info(this ComWrapper<ICamApiMcdNode> nodeCom)
```

#### Parameters

`nodeCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMcdNode](CAMAPI.TechOperation.ICamApiMcdNode.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_McdNodeHelper_IsError_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiMcdNode__"></a> IsError\(ComWrapper<ICamApiMcdNode\>\)

Whether the node carries any simulation error (gouge, collision, holder
contact, plunge angle, axis travel, rapid contact, compensation, tool
overload, turn direction).

```csharp
public static bool IsError(this ComWrapper<ICamApiMcdNode> nodeCom)
```

#### Parameters

`nodeCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMcdNode](CAMAPI.TechOperation.ICamApiMcdNode.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

