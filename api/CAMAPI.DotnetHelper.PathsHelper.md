# <a id="CAMAPI_DotnetHelper_PathsHelper"></a> Class PathsHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiPaths](CAMAPI.Singletons.ICamApiPaths.md)

```csharp
public static class PathsHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[PathsHelper](CAMAPI.DotnetHelper.PathsHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_PathsHelper_ConfigFolder_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Singletons_ICamApiPaths__"></a> ConfigFolder\(ComWrapper<ICamApiPaths\>\)

Folder, where all configuration files are stored

```csharp
public static string ConfigFolder(this ComWrapper<ICamApiPaths> pathsCom)
```

#### Parameters

`pathsCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPaths](CAMAPI.Singletons.ICamApiPaths.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_PathsHelper_ExamplesFolder_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Singletons_ICamApiPaths__"></a> ExamplesFolder\(ComWrapper<ICamApiPaths\>\)

Folder, where example projects are stored

```csharp
public static string ExamplesFolder(this ComWrapper<ICamApiPaths> pathsCom)
```

#### Parameters

`pathsCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPaths](CAMAPI.Singletons.ICamApiPaths.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_PathsHelper_InterpretersFolder_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Singletons_ICamApiPaths__"></a> InterpretersFolder\(ComWrapper<ICamApiPaths\>\)

Folder, where interpreters are stored

```csharp
public static string InterpretersFolder(this ComWrapper<ICamApiPaths> pathsCom)
```

#### Parameters

`pathsCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPaths](CAMAPI.Singletons.ICamApiPaths.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_PathsHelper_LibrariesFolder_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Singletons_ICamApiPaths__"></a> LibrariesFolder\(ComWrapper<ICamApiPaths\>\)

Folder, where help libraries are stored

```csharp
public static string LibrariesFolder(this ComWrapper<ICamApiPaths> pathsCom)
```

#### Parameters

`pathsCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPaths](CAMAPI.Singletons.ICamApiPaths.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_PathsHelper_MachinesFolder_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Singletons_ICamApiPaths__"></a> MachinesFolder\(ComWrapper<ICamApiPaths\>\)

Folder, where machines are stored

```csharp
public static string MachinesFolder(this ComWrapper<ICamApiPaths> pathsCom)
```

#### Parameters

`pathsCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPaths](CAMAPI.Singletons.ICamApiPaths.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_PathsHelper_MainProgramFolder_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Singletons_ICamApiPaths__"></a> MainProgramFolder\(ComWrapper<ICamApiPaths\>\)

Folder, where application was installed (without specified platform)

```csharp
public static string MainProgramFolder(this ComWrapper<ICamApiPaths> pathsCom)
```

#### Parameters

`pathsCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPaths](CAMAPI.Singletons.ICamApiPaths.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_PathsHelper_ModelsFolder_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Singletons_ICamApiPaths__"></a> ModelsFolder\(ComWrapper<ICamApiPaths\>\)

Folder, where models are stored

```csharp
public static string ModelsFolder(this ComWrapper<ICamApiPaths> pathsCom)
```

#### Parameters

`pathsCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPaths](CAMAPI.Singletons.ICamApiPaths.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_PathsHelper_NCProgramsFolder_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Singletons_ICamApiPaths__"></a> NCProgramsFolder\(ComWrapper<ICamApiPaths\>\)

Folder, where NC programs are stored

```csharp
public static string NCProgramsFolder(this ComWrapper<ICamApiPaths> pathsCom)
```

#### Parameters

`pathsCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPaths](CAMAPI.Singletons.ICamApiPaths.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_PathsHelper_OperationsFolder_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Singletons_ICamApiPaths__"></a> OperationsFolder\(ComWrapper<ICamApiPaths\>\)

Folder, where XML with additional operations information are stored

```csharp
public static string OperationsFolder(this ComWrapper<ICamApiPaths> pathsCom)
```

#### Parameters

`pathsCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPaths](CAMAPI.Singletons.ICamApiPaths.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_PathsHelper_PostprocessorsFolder_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Singletons_ICamApiPaths__"></a> PostprocessorsFolder\(ComWrapper<ICamApiPaths\>\)

Folder, where postprocessors are stored

```csharp
public static string PostprocessorsFolder(this ComWrapper<ICamApiPaths> pathsCom)
```

#### Parameters

`pathsCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPaths](CAMAPI.Singletons.ICamApiPaths.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_PathsHelper_TryReducePath_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Singletons_ICamApiPaths__System_String_"></a> TryReducePath\(ComWrapper<ICamApiPaths\>, string\)

Replace path with CAM application variables

```csharp
public static string TryReducePath(this ComWrapper<ICamApiPaths> pathsCom, string fullPath)
```

#### Parameters

`pathsCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPaths](CAMAPI.Singletons.ICamApiPaths.md)\>

`fullPath` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_PathsHelper_TryUnfoldPath_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Singletons_ICamApiPaths__System_String_"></a> TryUnfoldPath\(ComWrapper<ICamApiPaths\>, string\)

Replace CAM application variables with real variables

```csharp
public static string TryUnfoldPath(this ComWrapper<ICamApiPaths> pathsCom, string reducedPath)
```

#### Parameters

`pathsCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPaths](CAMAPI.Singletons.ICamApiPaths.md)\>

`reducedPath` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_PathsHelper_UserExtensionsFolder_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Singletons_ICamApiPaths__"></a> UserExtensionsFolder\(ComWrapper<ICamApiPaths\>\)

Folder, where user extensions are stored

```csharp
public static string UserExtensionsFolder(this ComWrapper<ICamApiPaths> pathsCom)
```

#### Parameters

`pathsCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPaths](CAMAPI.Singletons.ICamApiPaths.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

