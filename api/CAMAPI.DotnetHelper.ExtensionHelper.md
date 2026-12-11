# <a id="CAMAPI_DotnetHelper_ExtensionHelper"></a> Class ExtensionHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [IExtension](CAMAPI.Extensions.IExtension.md)

```csharp
public static class ExtensionHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ExtensionHelper](CAMAPI.DotnetHelper.ExtensionHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_ExtensionHelper_Info_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtension__"></a> Info\(ComWrapper<IExtension\>\)

Information about extension type

```csharp
public static ComWrapper<IExtensionInfo> Info(this ComWrapper<IExtension> extCom)
```

#### Parameters

`extCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtension](CAMAPI.Extensions.IExtension.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionInfo](CAMAPI.Extensions.IExtensionInfo.md)\>

### <a id="CAMAPI_DotnetHelper_ExtensionHelper_SetInfo_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtension__CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionInfo__"></a> SetInfo\(ComWrapper<IExtension\>, ComWrapper<IExtensionInfo\>\)

Set information about extension type

```csharp
public static void SetInfo(this ComWrapper<IExtension> extCom, ComWrapper<IExtensionInfo> value)
```

#### Parameters

`extCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtension](CAMAPI.Extensions.IExtension.md)\>

`value` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionInfo](CAMAPI.Extensions.IExtensionInfo.md)\>

