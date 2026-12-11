# <a id="CAMAPI_DotnetHelper_LibraryBuilderExtensionHelper"></a> Class LibraryBuilderExtensionHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [IExtensionLibraryBuilder](CAMAPI.Extensions.IExtensionLibraryBuilder.md), the entry point of an extension of the library_builder group

```csharp
public static class LibraryBuilderExtensionHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[LibraryBuilderExtensionHelper](CAMAPI.DotnetHelper.LibraryBuilderExtensionHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Fields

### <a id="CAMAPI_DotnetHelper_LibraryBuilderExtensionHelper_CSharpId"></a> CSharpId

Id of the extension that builds libraries from C# projects

```csharp
public const string CSharpId = "Extension.LibraryBuilder.CSharp"
```

#### Field Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_LibraryBuilderExtensionHelper_Group"></a> Group

Group of the extensions that build extension libraries

```csharp
public const string Group = "library_builder"
```

#### Field Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

## Methods

### <a id="CAMAPI_DotnetHelper_LibraryBuilderExtensionHelper_CreateBuilder_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionLibraryBuilder__"></a> CreateBuilder\(ComWrapper<IExtensionLibraryBuilder\>\)

Create a new builder; throws with the reason when the build environment of the language is not usable

```csharp
public static ComWrapper<ICamApiExtensionLibraryBuilder> CreateBuilder(this ComWrapper<IExtensionLibraryBuilder> extensionCom)
```

#### Parameters

`extensionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionLibraryBuilder](CAMAPI.Extensions.IExtensionLibraryBuilder.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiExtensionLibraryBuilder](CAMAPI.Extensions.ICamApiExtensionLibraryBuilder.md)\>

### <a id="CAMAPI_DotnetHelper_LibraryBuilderExtensionHelper_GetCSharpLibraryBuilder"></a> GetCSharpLibraryBuilder\(\)

Get the extension that builds libraries from C# projects

```csharp
public static ComWrapper<IExtensionLibraryBuilder> GetCSharpLibraryBuilder()
```

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionLibraryBuilder](CAMAPI.Extensions.IExtensionLibraryBuilder.md)\>

### <a id="CAMAPI_DotnetHelper_LibraryBuilderExtensionHelper_GetLibraryBuilder_System_String_"></a> GetLibraryBuilder\(string\)

Get the library builder extension with the given id

```csharp
public static ComWrapper<IExtensionLibraryBuilder> GetLibraryBuilder(string extensionId)
```

#### Parameters

`extensionId` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionLibraryBuilder](CAMAPI.Extensions.IExtensionLibraryBuilder.md)\>

