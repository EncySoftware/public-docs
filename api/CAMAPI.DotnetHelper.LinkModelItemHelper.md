# <a id="CAMAPI_DotnetHelper_LinkModelItemHelper"></a> Class LinkModelItemHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiLinkModelItem](CAMAPI.ModelFormerTypes.ICamApiLinkModelItem.md)

```csharp
public static class LinkModelItemHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[LinkModelItemHelper](CAMAPI.DotnetHelper.LinkModelItemHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_LinkModelItemHelper_IsSimpleLink_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiLinkModelItem__"></a> IsSimpleLink\(ComWrapper<ICamApiLinkModelItem\>\)

```csharp
public static bool IsSimpleLink(this ComWrapper<ICamApiLinkModelItem> linkCom)
```

#### Parameters

`linkCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiLinkModelItem](CAMAPI.ModelFormerTypes.ICamApiLinkModelItem.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_LinkModelItemHelper_LinkModelFormer_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiLinkModelItem__"></a> LinkModelFormer\(ComWrapper<ICamApiLinkModelItem\>\)

```csharp
public static ComWrapper<ICamApiModelFormer> LinkModelFormer(this ComWrapper<ICamApiLinkModelItem> linkCom)
```

#### Parameters

`linkCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiLinkModelItem](CAMAPI.ModelFormerTypes.ICamApiLinkModelItem.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormer](CAMAPI.ModelFormerTypes.ICamApiModelFormer.md)\>

