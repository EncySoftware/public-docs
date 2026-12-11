# <a id="CAMAPI_DotnetHelper_ExtensionLibraryBuilderHelper"></a> Class ExtensionLibraryBuilderHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiExtensionLibraryBuilder](CAMAPI.Extensions.ICamApiExtensionLibraryBuilder.md)

```csharp
public static class ExtensionLibraryBuilderHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ExtensionLibraryBuilderHelper](CAMAPI.DotnetHelper.ExtensionLibraryBuilderHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_ExtensionLibraryBuilderHelper_GetOutputFolder_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_ICamApiExtensionLibraryBuilder__"></a> GetOutputFolder\(ComWrapper<ICamApiExtensionLibraryBuilder\>\)

Folder to put the library and its *.settings.json into; empty means the bin subfolder of the project

```csharp
public static string GetOutputFolder(this ComWrapper<ICamApiExtensionLibraryBuilder> builderCom)
```

#### Parameters

`builderCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiExtensionLibraryBuilder](CAMAPI.Extensions.ICamApiExtensionLibraryBuilder.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ExtensionLibraryBuilderHelper_GetProjectPath_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_ICamApiExtensionLibraryBuilder__"></a> GetProjectPath\(ComWrapper<ICamApiExtensionLibraryBuilder\>\)

Folder of the project to build, or its project file

```csharp
public static string GetProjectPath(this ComWrapper<ICamApiExtensionLibraryBuilder> builderCom)
```

#### Parameters

`builderCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiExtensionLibraryBuilder](CAMAPI.Extensions.ICamApiExtensionLibraryBuilder.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ExtensionLibraryBuilderHelper_Run_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_ICamApiExtensionLibraryBuilder__"></a> Run\(ComWrapper<ICamApiExtensionLibraryBuilder\>\)

Start building the project and return the build at once; throws while the previous build of this builder is running

```csharp
public static ComWrapper<ICamApiExtensionLibraryBuild> Run(this ComWrapper<ICamApiExtensionLibraryBuilder> builderCom)
```

#### Parameters

`builderCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiExtensionLibraryBuilder](CAMAPI.Extensions.ICamApiExtensionLibraryBuilder.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiExtensionLibraryBuild](CAMAPI.Extensions.ICamApiExtensionLibraryBuild.md)\>

### <a id="CAMAPI_DotnetHelper_ExtensionLibraryBuilderHelper_SetOutputFolder_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_ICamApiExtensionLibraryBuilder__System_String_"></a> SetOutputFolder\(ComWrapper<ICamApiExtensionLibraryBuilder\>, string\)

Set the folder to put the library and its *.settings.json into

```csharp
public static void SetOutputFolder(this ComWrapper<ICamApiExtensionLibraryBuilder> builderCom, string value)
```

#### Parameters

`builderCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiExtensionLibraryBuilder](CAMAPI.Extensions.ICamApiExtensionLibraryBuilder.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ExtensionLibraryBuilderHelper_SetProjectPath_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_ICamApiExtensionLibraryBuilder__System_String_"></a> SetProjectPath\(ComWrapper<ICamApiExtensionLibraryBuilder\>, string\)

Set the folder of the project to build, or its project file

```csharp
public static void SetProjectPath(this ComWrapper<ICamApiExtensionLibraryBuilder> builderCom, string value)
```

#### Parameters

`builderCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiExtensionLibraryBuilder](CAMAPI.Extensions.ICamApiExtensionLibraryBuilder.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ExtensionLibraryBuilderHelper_TryRun_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_ICamApiExtensionLibraryBuilder__CAMAPI_ResultStatus_TResultStatus__"></a> TryRun\(ComWrapper<ICamApiExtensionLibraryBuilder\>, out TResultStatus\)

Start building the project; returns null and the reason when the build cannot start

```csharp
public static ComWrapper<ICamApiExtensionLibraryBuild>? TryRun(this ComWrapper<ICamApiExtensionLibraryBuilder> builderCom, out TResultStatus status)
```

#### Parameters

`builderCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiExtensionLibraryBuilder](CAMAPI.Extensions.ICamApiExtensionLibraryBuilder.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiExtensionLibraryBuild](CAMAPI.Extensions.ICamApiExtensionLibraryBuild.md)\>?

