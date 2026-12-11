# <a id="CAMIPC_DotnetHelper_LibraryBuilderExtensionHelper"></a> Class LibraryBuilderExtensionHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [IIpcExtensionLibraryBuilder](CAMIPC.ExtensionManager.IIpcExtensionLibraryBuilder.md), the entry point of an extension of the library_builder group

```csharp
public static class LibraryBuilderExtensionHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[LibraryBuilderExtensionHelper](CAMIPC.DotnetHelper.LibraryBuilderExtensionHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Fields

### <a id="CAMIPC_DotnetHelper_LibraryBuilderExtensionHelper_CSharpId"></a> CSharpId

Id of the extension that builds libraries from C# projects

```csharp
public const string CSharpId = "Extension.LibraryBuilder.CSharp"
```

#### Field Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_LibraryBuilderExtensionHelper_Group"></a> Group

Group of the extensions that build extension libraries

```csharp
public const string Group = "library_builder"
```

#### Field Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

## Methods

### <a id="CAMIPC_DotnetHelper_LibraryBuilderExtensionHelper_CreateBuilder_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_IIpcExtensionLibraryBuilder__"></a> CreateBuilder\(ComWrapper<IIpcExtensionLibraryBuilder\>\)

Create a new builder; throws with the reason when the build environment of the language is not usable

```csharp
public static ComWrapper<ICamIpcExtensionLibraryBuilder> CreateBuilder(this ComWrapper<IIpcExtensionLibraryBuilder> extensionCom)
```

#### Parameters

`extensionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IIpcExtensionLibraryBuilder](CAMIPC.ExtensionManager.IIpcExtensionLibraryBuilder.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcExtensionLibraryBuilder](CAMIPC.ExtensionManager.ICamIpcExtensionLibraryBuilder.md)\>

### <a id="CAMIPC_DotnetHelper_LibraryBuilderExtensionHelper_GetCSharpLibraryBuilder_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcApplication__"></a> GetCSharpLibraryBuilder\(ComWrapper<ICamIpcApplication\>\)

Get the extension that builds libraries from C# projects

```csharp
public static ComWrapper<IIpcExtensionLibraryBuilder> GetCSharpLibraryBuilder(this ComWrapper<ICamIpcApplication> app)
```

#### Parameters

`app` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcApplication](CAMIPC.Application.ICamIpcApplication.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IIpcExtensionLibraryBuilder](CAMIPC.ExtensionManager.IIpcExtensionLibraryBuilder.md)\>

### <a id="CAMIPC_DotnetHelper_LibraryBuilderExtensionHelper_GetLibraryBuilder_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcApplication__System_String_"></a> GetLibraryBuilder\(ComWrapper<ICamIpcApplication\>, string\)

Get the library builder extension with the given id

```csharp
public static ComWrapper<IIpcExtensionLibraryBuilder> GetLibraryBuilder(this ComWrapper<ICamIpcApplication> app, string extensionId)
```

#### Parameters

`app` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcApplication](CAMIPC.Application.ICamIpcApplication.md)\>

`extensionId` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IIpcExtensionLibraryBuilder](CAMIPC.ExtensionManager.IIpcExtensionLibraryBuilder.md)\>

### <a id="CAMIPC_DotnetHelper_LibraryBuilderExtensionHelper_GetLibraryBuilderIds_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcApplication__"></a> GetLibraryBuilderIds\(ComWrapper<ICamIpcApplication\>\)

Ids of the library builder extensions available in CAM

```csharp
public static List<string> GetLibraryBuilderIds(this ComWrapper<ICamIpcApplication> app)
```

#### Parameters

`app` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcApplication](CAMIPC.Application.ICamIpcApplication.md)\>

#### Returns

 [List](https://learn.microsoft.com/dotnet/api/system.collections.generic.list\-1)<[string](https://learn.microsoft.com/dotnet/api/system.string)\>

