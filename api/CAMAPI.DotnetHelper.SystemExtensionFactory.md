# <a id="CAMAPI_DotnetHelper_SystemExtensionFactory"></a> Class SystemExtensionFactory

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Factory for creating system extensions and releasing used objects after creation

```csharp
public static class SystemExtensionFactory
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[SystemExtensionFactory](CAMAPI.DotnetHelper.SystemExtensionFactory.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_SystemExtensionFactory_CreateExtension__1_System_String_"></a> CreateExtension<T\>\(string\)

Create instance of extension by type id. All objects are released after creation,
except the extension itself. Created object will be disposable, so it will be released
after using

```csharp
public static ComWrapper<T> CreateExtension<T>(string extensionTypeId)
```

#### Parameters

`extensionTypeId` [string](https://learn.microsoft.com/dotnet/api/system.string)

Unique identifier of extension

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<T\>

Instance of extension

#### Type Parameters

`T` 

Type, which extension should be casted to

### <a id="CAMAPI_DotnetHelper_SystemExtensionFactory_GetApplication"></a> GetApplication\(\)

Get the running CAM application via its singleton. Lets a global extension
reach the application from OnSCInitializing, where no context is provided.

```csharp
public static ComWrapper<ICamApiApplication> GetApplication()
```

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiApplication](CAMAPI.Application.ICamApiApplication.md)\>

### <a id="CAMAPI_DotnetHelper_SystemExtensionFactory_GetGeomFile"></a> GetGeomFile\(\)

Get geometry file factory singleton

```csharp
public static ComWrapper<ISTGeomFiler> GetGeomFile()
```

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ISTGeomFiler](STGeomApiTypes.ISTGeomFiler.md)\>

### <a id="CAMAPI_DotnetHelper_SystemExtensionFactory_GetPathsHelper"></a> GetPathsHelper\(\)

Get singleton helper for paths operations

```csharp
public static ComWrapper<ICamApiPaths> GetPathsHelper()
```

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPaths](CAMAPI.Singletons.ICamApiPaths.md)\>

### <a id="CAMAPI_DotnetHelper_SystemExtensionFactory_GetSingletonExtension__1_System_String_"></a> GetSingletonExtension<T\>\(string\)

Create instance of extension by type id. All objects are released after creation,
except the extension itself.

```csharp
public static ComWrapper<T> GetSingletonExtension<T>(string extensionTypeId)
```

#### Parameters

`extensionTypeId` [string](https://learn.microsoft.com/dotnet/api/system.string)

Unique identifier of extension

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<T\>

Instance of extension

#### Type Parameters

`T` 

Type, which extension should be casted to

