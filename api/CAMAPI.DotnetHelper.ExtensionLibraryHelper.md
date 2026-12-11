# <a id="CAMAPI_DotnetHelper_ExtensionLibraryHelper"></a> Class ExtensionLibraryHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [IExtensionLibrary](CAMAPI.Extensions.IExtensionLibrary.md)

```csharp
public static class ExtensionLibraryHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ExtensionLibraryHelper](CAMAPI.DotnetHelper.ExtensionLibraryHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_ExtensionLibraryHelper_Extensions_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionLibrary__"></a> Extensions\(ComWrapper<IExtensionLibrary\>\)

List of extensions included into the library

```csharp
public static ComWrapper<IListExtension> Extensions(this ComWrapper<IExtensionLibrary> libCom)
```

#### Parameters

`libCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionLibrary](CAMAPI.Extensions.IExtensionLibrary.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IListExtension](CAMAPI.Extensions.IListExtension.md)\>

### <a id="CAMAPI_DotnetHelper_ExtensionLibraryHelper_Info_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionLibrary__"></a> Info\(ComWrapper<IExtensionLibrary\>\)

Properties of library

```csharp
public static ComWrapper<IExtensionLibraryInfo> Info(this ComWrapper<IExtensionLibrary> libCom)
```

#### Parameters

`libCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionLibrary](CAMAPI.Extensions.IExtensionLibrary.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionLibraryInfo](CAMAPI.Extensions.IExtensionLibraryInfo.md)\>

