# <a id="CAMAPI_DotnetHelper_ExtensionInstanceInfoHelper"></a> Class ExtensionInstanceInfoHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [IExtensionInstanceInfo](CAMAPI.Extensions.IExtensionInstanceInfo.md)

```csharp
public static class ExtensionInstanceInfoHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ExtensionInstanceInfoHelper](CAMAPI.DotnetHelper.ExtensionInstanceInfoHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_ExtensionInstanceInfoHelper_Id_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionInstanceInfo__"></a> Id\(ComWrapper<IExtensionInstanceInfo\>\)

Unique identifier of extension in global list of extensions among all instances

```csharp
public static long Id(this ComWrapper<IExtensionInstanceInfo> extCom)
```

#### Parameters

`extCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionInstanceInfo](CAMAPI.Extensions.IExtensionInstanceInfo.md)\>

#### Returns

 [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="CAMAPI_DotnetHelper_ExtensionInstanceInfoHelper_SetId_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionInstanceInfo__System_Int64_"></a> SetId\(ComWrapper<IExtensionInstanceInfo\>, long\)

Set unique identifier of extension in global list of extensions among all instances

```csharp
public static void SetId(this ComWrapper<IExtensionInstanceInfo> extCom, long value)
```

#### Parameters

`extCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionInstanceInfo](CAMAPI.Extensions.IExtensionInstanceInfo.md)\>

`value` [long](https://learn.microsoft.com/dotnet/api/system.int64)

