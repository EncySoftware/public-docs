# <a id="CAMIPC_DotnetHelper_ExtensionLibraryBuilderHelper"></a> Class ExtensionLibraryBuilderHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcExtensionLibraryBuilder](CAMIPC.ExtensionManager.ICamIpcExtensionLibraryBuilder.md)

```csharp
public static class ExtensionLibraryBuilderHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ExtensionLibraryBuilderHelper](CAMIPC.DotnetHelper.ExtensionLibraryBuilderHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_ExtensionLibraryBuilderHelper_GetOutputFolder_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_ICamIpcExtensionLibraryBuilder__"></a> GetOutputFolder\(ComWrapper<ICamIpcExtensionLibraryBuilder\>\)

Folder to put the library and its *.settings.json into; empty means the bin subfolder of the project

```csharp
public static string GetOutputFolder(this ComWrapper<ICamIpcExtensionLibraryBuilder> builderCom)
```

#### Parameters

`builderCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcExtensionLibraryBuilder](CAMIPC.ExtensionManager.ICamIpcExtensionLibraryBuilder.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_ExtensionLibraryBuilderHelper_GetProjectPath_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_ICamIpcExtensionLibraryBuilder__"></a> GetProjectPath\(ComWrapper<ICamIpcExtensionLibraryBuilder\>\)

Folder of the project to build, or its project file

```csharp
public static string GetProjectPath(this ComWrapper<ICamIpcExtensionLibraryBuilder> builderCom)
```

#### Parameters

`builderCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcExtensionLibraryBuilder](CAMIPC.ExtensionManager.ICamIpcExtensionLibraryBuilder.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_ExtensionLibraryBuilderHelper_Run_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_ICamIpcExtensionLibraryBuilder__"></a> Run\(ComWrapper<ICamIpcExtensionLibraryBuilder\>\)

Start building the project and return the build at once; throws while the previous build of this builder is running

```csharp
public static ComWrapper<ICamIpcExtensionLibraryBuild> Run(this ComWrapper<ICamIpcExtensionLibraryBuilder> builderCom)
```

#### Parameters

`builderCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcExtensionLibraryBuilder](CAMIPC.ExtensionManager.ICamIpcExtensionLibraryBuilder.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcExtensionLibraryBuild](CAMIPC.ExtensionManager.ICamIpcExtensionLibraryBuild.md)\>

### <a id="CAMIPC_DotnetHelper_ExtensionLibraryBuilderHelper_SetOutputFolder_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_ICamIpcExtensionLibraryBuilder__System_String_"></a> SetOutputFolder\(ComWrapper<ICamIpcExtensionLibraryBuilder\>, string\)

Set the folder to put the library and its *.settings.json into

```csharp
public static void SetOutputFolder(this ComWrapper<ICamIpcExtensionLibraryBuilder> builderCom, string value)
```

#### Parameters

`builderCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcExtensionLibraryBuilder](CAMIPC.ExtensionManager.ICamIpcExtensionLibraryBuilder.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_ExtensionLibraryBuilderHelper_SetProjectPath_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_ICamIpcExtensionLibraryBuilder__System_String_"></a> SetProjectPath\(ComWrapper<ICamIpcExtensionLibraryBuilder\>, string\)

Set the folder of the project to build, or its project file

```csharp
public static void SetProjectPath(this ComWrapper<ICamIpcExtensionLibraryBuilder> builderCom, string value)
```

#### Parameters

`builderCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcExtensionLibraryBuilder](CAMIPC.ExtensionManager.ICamIpcExtensionLibraryBuilder.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

