# <a id="CAMAPI_DotnetHelper_ExtensionLibraryInfoHelper"></a> Class ExtensionLibraryInfoHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [IExtensionLibraryInfo](CAMAPI.Extensions.IExtensionLibraryInfo.md)

```csharp
public static class ExtensionLibraryInfoHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ExtensionLibraryInfoHelper](CAMAPI.DotnetHelper.ExtensionLibraryInfoHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_ExtensionLibraryInfoHelper_Author_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionLibraryInfo__"></a> Author\(ComWrapper<IExtensionLibraryInfo\>\)

Author of library

```csharp
public static string Author(this ComWrapper<IExtensionLibraryInfo> libCom)
```

#### Parameters

`libCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionLibraryInfo](CAMAPI.Extensions.IExtensionLibraryInfo.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ExtensionLibraryInfoHelper_AvailableVersions_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionLibraryInfo__"></a> AvailableVersions\(ComWrapper<IExtensionLibraryInfo\>\)

Copy of the versions of the library in the extension store, newest first; IsNull when the store has not written
versions of the library, empty when the store has none. Read it again to see versions the store writes while CAM
runs. The installed version is the one whose Version equals Version of the library ignoring case

```csharp
public static ComWrapper<ICamApiExtensionVersionList> AvailableVersions(this ComWrapper<IExtensionLibraryInfo> libCom)
```

#### Parameters

`libCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionLibraryInfo](CAMAPI.Extensions.IExtensionLibraryInfo.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiExtensionVersionList](CAMAPI.Extensions.ICamApiExtensionVersionList.md)\>

### <a id="CAMAPI_DotnetHelper_ExtensionLibraryInfoHelper_Description_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionLibraryInfo__"></a> Description\(ComWrapper<IExtensionLibraryInfo\>\)

Description of library

```csharp
public static string Description(this ComWrapper<IExtensionLibraryInfo> libCom)
```

#### Parameters

`libCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionLibraryInfo](CAMAPI.Extensions.IExtensionLibraryInfo.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ExtensionLibraryInfoHelper_ExtensionName_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionLibraryInfo__"></a> ExtensionName\(ComWrapper<IExtensionLibraryInfo\>\)

Name of the extension in the extension store, from its *.license sidecar. Empty for
a library without a sidecar or not checked yet

```csharp
public static string ExtensionName(this ComWrapper<IExtensionLibraryInfo> libCom)
```

#### Parameters

`libCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionLibraryInfo](CAMAPI.Extensions.IExtensionLibraryInfo.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ExtensionLibraryInfoHelper_IconPath_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionLibraryInfo__"></a> IconPath\(ComWrapper<IExtensionLibraryInfo\>\)

Icon path of library

```csharp
public static string IconPath(this ComWrapper<IExtensionLibraryInfo> libCom)
```

#### Parameters

`libCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionLibraryInfo](CAMAPI.Extensions.IExtensionLibraryInfo.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ExtensionLibraryInfoHelper_Id_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionLibraryInfo__"></a> Id\(ComWrapper<IExtensionLibraryInfo\>\)

ID of library

```csharp
public static string Id(this ComWrapper<IExtensionLibraryInfo> libCom)
```

#### Parameters

`libCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionLibraryInfo](CAMAPI.Extensions.IExtensionLibraryInfo.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ExtensionLibraryInfoHelper_LicenseStatus_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionLibraryInfo__"></a> LicenseStatus\(ComWrapper<IExtensionLibraryInfo\>\)

Result of checking the *.license sidecar of this library

```csharp
public static TExtensionLicenseStatus LicenseStatus(this ComWrapper<IExtensionLibraryInfo> libCom)
```

#### Parameters

`libCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionLibraryInfo](CAMAPI.Extensions.IExtensionLibraryInfo.md)\>

#### Returns

 [TExtensionLicenseStatus](CAMAPI.Extensions.TExtensionLicenseStatus.md)

### <a id="CAMAPI_DotnetHelper_ExtensionLibraryInfoHelper_LoadEvents_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionLibraryInfo__"></a> LoadEvents\(ComWrapper<IExtensionLibraryInfo\>\)

List of events, when extension should be loaded

```csharp
public static ComWrapper<IListString> LoadEvents(this ComWrapper<IExtensionLibraryInfo> libCom)
```

#### Parameters

`libCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionLibraryInfo](CAMAPI.Extensions.IExtensionLibraryInfo.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IListString](CAMAPI.Generic.List.IListString.md)\>

### <a id="CAMAPI_DotnetHelper_ExtensionLibraryInfoHelper_LoaderType_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionLibraryInfo__"></a> LoaderType\(ComWrapper<IExtensionLibraryInfo\>\)

Type of loader of extension

```csharp
public static TExtensionLoaderType LoaderType(this ComWrapper<IExtensionLibraryInfo> libCom)
```

#### Parameters

`libCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionLibraryInfo](CAMAPI.Extensions.IExtensionLibraryInfo.md)\>

#### Returns

 [TExtensionLoaderType](CAMAPI.Extensions.TExtensionLoaderType.md)

### <a id="CAMAPI_DotnetHelper_ExtensionLibraryInfoHelper_ModulePath_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionLibraryInfo__"></a> ModulePath\(ComWrapper<IExtensionLibraryInfo\>\)

Path to source file of library

```csharp
public static string ModulePath(this ComWrapper<IExtensionLibraryInfo> libCom)
```

#### Parameters

`libCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionLibraryInfo](CAMAPI.Extensions.IExtensionLibraryInfo.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ExtensionLibraryInfoHelper_Name_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionLibraryInfo__"></a> Name\(ComWrapper<IExtensionLibraryInfo\>\)

Name of library

```csharp
public static string Name(this ComWrapper<IExtensionLibraryInfo> libCom)
```

#### Parameters

`libCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionLibraryInfo](CAMAPI.Extensions.IExtensionLibraryInfo.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ExtensionLibraryInfoHelper_PackageId_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionLibraryInfo__"></a> PackageId\(ComWrapper<IExtensionLibraryInfo\>\)

Id of the package the library is published under in the extension store, from its
*.license sidecar. Empty for a library without a sidecar or not checked yet

```csharp
public static string PackageId(this ComWrapper<IExtensionLibraryInfo> libCom)
```

#### Parameters

`libCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionLibraryInfo](CAMAPI.Extensions.IExtensionLibraryInfo.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ExtensionLibraryInfoHelper_SettingsPath_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionLibraryInfo__"></a> SettingsPath\(ComWrapper<IExtensionLibraryInfo\>\)

Path to the *.settings.json this library was registered from

```csharp
public static string SettingsPath(this ComWrapper<IExtensionLibraryInfo> libCom)
```

#### Parameters

`libCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionLibraryInfo](CAMAPI.Extensions.IExtensionLibraryInfo.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ExtensionLibraryInfoHelper_Tags_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionLibraryInfo__"></a> Tags\(ComWrapper<IExtensionLibraryInfo\>\)

Tags of library

```csharp
public static string Tags(this ComWrapper<IExtensionLibraryInfo> libCom)
```

#### Parameters

`libCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionLibraryInfo](CAMAPI.Extensions.IExtensionLibraryInfo.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ExtensionLibraryInfoHelper_UnloadMode_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionLibraryInfo__"></a> UnloadMode\(ComWrapper<IExtensionLibraryInfo\>\)

Unload mode of extension

```csharp
public static TExtensionUnloadMode UnloadMode(this ComWrapper<IExtensionLibraryInfo> libCom)
```

#### Parameters

`libCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionLibraryInfo](CAMAPI.Extensions.IExtensionLibraryInfo.md)\>

#### Returns

 [TExtensionUnloadMode](CAMAPI.Extensions.TExtensionUnloadMode.md)

### <a id="CAMAPI_DotnetHelper_ExtensionLibraryInfoHelper_Version_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionLibraryInfo__"></a> Version\(ComWrapper<IExtensionLibraryInfo\>\)

Version of library

```csharp
public static string Version(this ComWrapper<IExtensionLibraryInfo> libCom)
```

#### Parameters

`libCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionLibraryInfo](CAMAPI.Extensions.IExtensionLibraryInfo.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

