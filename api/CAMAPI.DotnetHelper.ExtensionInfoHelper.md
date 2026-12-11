# <a id="CAMAPI_DotnetHelper_ExtensionInfoHelper"></a> Class ExtensionInfoHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [IExtensionInfo](CAMAPI.Extensions.IExtensionInfo.md)

```csharp
public static class ExtensionInfoHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ExtensionInfoHelper](CAMAPI.DotnetHelper.ExtensionInfoHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_ExtensionInfoHelper_InstanceInfo_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionInfo__"></a> InstanceInfo\(ComWrapper<IExtensionInfo\>\)

Information about current instance of extension

```csharp
public static ComWrapper<IExtensionInstanceInfo> InstanceInfo(this ComWrapper<IExtensionInfo> extCom)
```

#### Parameters

`extCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionInfo](CAMAPI.Extensions.IExtensionInfo.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionInstanceInfo](CAMAPI.Extensions.IExtensionInstanceInfo.md)\>

### <a id="CAMAPI_DotnetHelper_ExtensionInfoHelper_SetInstanceInfo_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionInfo__CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionInstanceInfo__"></a> SetInstanceInfo\(ComWrapper<IExtensionInfo\>, ComWrapper<IExtensionInstanceInfo\>\)

Set information about current instance of extension

```csharp
public static void SetInstanceInfo(this ComWrapper<IExtensionInfo> extCom, ComWrapper<IExtensionInstanceInfo> value)
```

#### Parameters

`extCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionInfo](CAMAPI.Extensions.IExtensionInfo.md)\>

`value` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionInstanceInfo](CAMAPI.Extensions.IExtensionInstanceInfo.md)\>

### <a id="CAMAPI_DotnetHelper_ExtensionInfoHelper_SetTypeInfo_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionInfo__CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionTypeInfo__"></a> SetTypeInfo\(ComWrapper<IExtensionInfo\>, ComWrapper<IExtensionTypeInfo\>\)

Set information about extension type

```csharp
public static void SetTypeInfo(this ComWrapper<IExtensionInfo> extCom, ComWrapper<IExtensionTypeInfo> value)
```

#### Parameters

`extCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionInfo](CAMAPI.Extensions.IExtensionInfo.md)\>

`value` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionTypeInfo](CAMAPI.Extensions.IExtensionTypeInfo.md)\>

### <a id="CAMAPI_DotnetHelper_ExtensionInfoHelper_TypeInfo_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionInfo__"></a> TypeInfo\(ComWrapper<IExtensionInfo\>\)

Information about extension type

```csharp
public static ComWrapper<IExtensionTypeInfo> TypeInfo(this ComWrapper<IExtensionInfo> extCom)
```

#### Parameters

`extCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionInfo](CAMAPI.Extensions.IExtensionInfo.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionTypeInfo](CAMAPI.Extensions.IExtensionTypeInfo.md)\>

