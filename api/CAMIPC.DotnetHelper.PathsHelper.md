# <a id="CAMIPC_DotnetHelper_PathsHelper"></a> Class PathsHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcPaths](CAMIPC.Singletons.ICamIpcPaths.md)

```csharp
public static class PathsHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[PathsHelper](CAMIPC.DotnetHelper.PathsHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_PathsHelper_ConfigFolder_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Singletons_ICamIpcPaths__"></a> ConfigFolder\(ComWrapper<ICamIpcPaths\>\)

Folder, where all configuration files are stored

```csharp
public static string ConfigFolder(this ComWrapper<ICamIpcPaths> pathsCom)
```

#### Parameters

`pathsCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPaths](CAMIPC.Singletons.ICamIpcPaths.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_PathsHelper_ExamplesFolder_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Singletons_ICamIpcPaths__"></a> ExamplesFolder\(ComWrapper<ICamIpcPaths\>\)

Folder, where example projects are stored

```csharp
public static string ExamplesFolder(this ComWrapper<ICamIpcPaths> pathsCom)
```

#### Parameters

`pathsCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPaths](CAMIPC.Singletons.ICamIpcPaths.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_PathsHelper_GetInstanceId_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Singletons_ICamIpcPaths__"></a> GetInstanceId\(ComWrapper<ICamIpcPaths\>\)

Get unique identifier of current instance (used in IPC messages)

```csharp
public static string GetInstanceId(this ComWrapper<ICamIpcPaths> pathsCom)
```

#### Parameters

`pathsCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPaths](CAMIPC.Singletons.ICamIpcPaths.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_PathsHelper_InterpretersFolder_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Singletons_ICamIpcPaths__"></a> InterpretersFolder\(ComWrapper<ICamIpcPaths\>\)

Folder, where application was installed (without specified platform)

```csharp
public static string InterpretersFolder(this ComWrapper<ICamIpcPaths> pathsCom)
```

#### Parameters

`pathsCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPaths](CAMIPC.Singletons.ICamIpcPaths.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_PathsHelper_LibrariesFolder_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Singletons_ICamIpcPaths__"></a> LibrariesFolder\(ComWrapper<ICamIpcPaths\>\)

Folder, where help libraries are stored

```csharp
public static string LibrariesFolder(this ComWrapper<ICamIpcPaths> pathsCom)
```

#### Parameters

`pathsCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPaths](CAMIPC.Singletons.ICamIpcPaths.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_PathsHelper_MachinesFolder_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Singletons_ICamIpcPaths__"></a> MachinesFolder\(ComWrapper<ICamIpcPaths\>\)

Folder, where machines are stored

```csharp
public static string MachinesFolder(this ComWrapper<ICamIpcPaths> pathsCom)
```

#### Parameters

`pathsCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPaths](CAMIPC.Singletons.ICamIpcPaths.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_PathsHelper_MainProgramFolder_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Singletons_ICamIpcPaths__"></a> MainProgramFolder\(ComWrapper<ICamIpcPaths\>\)

Get unique identifier of current instance (used in IPC messages)

```csharp
public static string MainProgramFolder(this ComWrapper<ICamIpcPaths> pathsCom)
```

#### Parameters

`pathsCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPaths](CAMIPC.Singletons.ICamIpcPaths.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_PathsHelper_ModelsFolder_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Singletons_ICamIpcPaths__"></a> ModelsFolder\(ComWrapper<ICamIpcPaths\>\)

Folder, where interpreters are stored

```csharp
public static string ModelsFolder(this ComWrapper<ICamIpcPaths> pathsCom)
```

#### Parameters

`pathsCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPaths](CAMIPC.Singletons.ICamIpcPaths.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_PathsHelper_NCProgramsFolder_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Singletons_ICamIpcPaths__"></a> NCProgramsFolder\(ComWrapper<ICamIpcPaths\>\)

Folder, where NC programs are stored

```csharp
public static string NCProgramsFolder(this ComWrapper<ICamIpcPaths> pathsCom)
```

#### Parameters

`pathsCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPaths](CAMIPC.Singletons.ICamIpcPaths.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_PathsHelper_OperationsFolder_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Singletons_ICamIpcPaths__"></a> OperationsFolder\(ComWrapper<ICamIpcPaths\>\)

Folder, where XML with additional operations information are stored

```csharp
public static string OperationsFolder(this ComWrapper<ICamIpcPaths> pathsCom)
```

#### Parameters

`pathsCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPaths](CAMIPC.Singletons.ICamIpcPaths.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_PathsHelper_PostprocessorsFolder_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Singletons_ICamIpcPaths__"></a> PostprocessorsFolder\(ComWrapper<ICamIpcPaths\>\)

Folder, where postprocessors are stored

```csharp
public static string PostprocessorsFolder(this ComWrapper<ICamIpcPaths> pathsCom)
```

#### Parameters

`pathsCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPaths](CAMIPC.Singletons.ICamIpcPaths.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_PathsHelper_TryReducePath_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Singletons_ICamIpcPaths__System_String_"></a> TryReducePath\(ComWrapper<ICamIpcPaths\>, string\)

Replace path with CAM application variables

```csharp
public static string TryReducePath(this ComWrapper<ICamIpcPaths> pathsCom, string fullPath)
```

#### Parameters

`pathsCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPaths](CAMIPC.Singletons.ICamIpcPaths.md)\>

`fullPath` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_PathsHelper_TryUnfoldPath_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Singletons_ICamIpcPaths__System_String_"></a> TryUnfoldPath\(ComWrapper<ICamIpcPaths\>, string\)

Replace CAM application variables with real variables

```csharp
public static string TryUnfoldPath(this ComWrapper<ICamIpcPaths> pathsCom, string reducedPath)
```

#### Parameters

`pathsCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPaths](CAMIPC.Singletons.ICamIpcPaths.md)\>

`reducedPath` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_PathsHelper_UserExtensionsFolder_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Singletons_ICamIpcPaths__"></a> UserExtensionsFolder\(ComWrapper<ICamIpcPaths\>\)

Folder, where user extensions are stored

```csharp
public static string UserExtensionsFolder(this ComWrapper<ICamIpcPaths> pathsCom)
```

#### Parameters

`pathsCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPaths](CAMIPC.Singletons.ICamIpcPaths.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

