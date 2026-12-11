# <a id="CAMIPC_DotnetHelper_ExtensionLibraryInfoHelper"></a> Class ExtensionLibraryInfoHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper functions for [IIpcExtensionLibraryInfo](CAMIPC.ExtensionManager.IIpcExtensionLibraryInfo.md)

```csharp
public static class ExtensionLibraryInfoHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ExtensionLibraryInfoHelper](CAMIPC.DotnetHelper.ExtensionLibraryInfoHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_ExtensionLibraryInfoHelper_GetAuthor_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_IIpcExtensionLibraryInfo__"></a> GetAuthor\(ComWrapper<IIpcExtensionLibraryInfo\>\)

Returns the author for a library

```csharp
public static string GetAuthor(this ComWrapper<IIpcExtensionLibraryInfo> libraryInfoCom)
```

#### Parameters

`libraryInfoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IIpcExtensionLibraryInfo](CAMIPC.ExtensionManager.IIpcExtensionLibraryInfo.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_ExtensionLibraryInfoHelper_GetAvailableVersions_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_IIpcExtensionLibraryInfo__"></a> GetAvailableVersions\(ComWrapper<IIpcExtensionLibraryInfo\>\)

Copy of the versions of the library in the extension store, newest first; IsNull when the store has not written
versions of the library, empty when the store has none. Get it again to see versions the store writes while CAM
runs. The installed version is the one whose Version equals Version of the library ignoring case

```csharp
public static ComWrapper<ICamIpcExtensionVersionList> GetAvailableVersions(this ComWrapper<IIpcExtensionLibraryInfo> libraryInfoCom)
```

#### Parameters

`libraryInfoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IIpcExtensionLibraryInfo](CAMIPC.ExtensionManager.IIpcExtensionLibraryInfo.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcExtensionVersionList](CAMIPC.ExtensionManager.ICamIpcExtensionVersionList.md)\>

### <a id="CAMIPC_DotnetHelper_ExtensionLibraryInfoHelper_GetDescription_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_IIpcExtensionLibraryInfo__"></a> GetDescription\(ComWrapper<IIpcExtensionLibraryInfo\>\)

Returns the description of the library

```csharp
public static string GetDescription(this ComWrapper<IIpcExtensionLibraryInfo> libraryInfoCom)
```

#### Parameters

`libraryInfoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IIpcExtensionLibraryInfo](CAMIPC.ExtensionManager.IIpcExtensionLibraryInfo.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_ExtensionLibraryInfoHelper_GetIconPath_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_IIpcExtensionLibraryInfo__"></a> GetIconPath\(ComWrapper<IIpcExtensionLibraryInfo\>\)

Returns the icon path for a library

```csharp
public static string GetIconPath(this ComWrapper<IIpcExtensionLibraryInfo> libraryInfoCom)
```

#### Parameters

`libraryInfoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IIpcExtensionLibraryInfo](CAMIPC.ExtensionManager.IIpcExtensionLibraryInfo.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_ExtensionLibraryInfoHelper_GetId_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_IIpcExtensionLibraryInfo__"></a> GetId\(ComWrapper<IIpcExtensionLibraryInfo\>\)

Returns the ID for a library

```csharp
public static string GetId(this ComWrapper<IIpcExtensionLibraryInfo> libraryInfoCom)
```

#### Parameters

`libraryInfoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IIpcExtensionLibraryInfo](CAMIPC.ExtensionManager.IIpcExtensionLibraryInfo.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_ExtensionLibraryInfoHelper_GetModulePath_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_IIpcExtensionLibraryInfo__"></a> GetModulePath\(ComWrapper<IIpcExtensionLibraryInfo\>\)

Returns the module path for a library

```csharp
public static string GetModulePath(this ComWrapper<IIpcExtensionLibraryInfo> libraryInfoCom)
```

#### Parameters

`libraryInfoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IIpcExtensionLibraryInfo](CAMIPC.ExtensionManager.IIpcExtensionLibraryInfo.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_ExtensionLibraryInfoHelper_GetName_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_IIpcExtensionLibraryInfo__"></a> GetName\(ComWrapper<IIpcExtensionLibraryInfo\>\)

Returns the name of the library

```csharp
public static string GetName(this ComWrapper<IIpcExtensionLibraryInfo> libraryInfoCom)
```

#### Parameters

`libraryInfoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IIpcExtensionLibraryInfo](CAMIPC.ExtensionManager.IIpcExtensionLibraryInfo.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_ExtensionLibraryInfoHelper_GetTags_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_IIpcExtensionLibraryInfo__"></a> GetTags\(ComWrapper<IIpcExtensionLibraryInfo\>\)

Returns the tags for a library

```csharp
public static string GetTags(this ComWrapper<IIpcExtensionLibraryInfo> libraryInfoCom)
```

#### Parameters

`libraryInfoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IIpcExtensionLibraryInfo](CAMIPC.ExtensionManager.IIpcExtensionLibraryInfo.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_ExtensionLibraryInfoHelper_GetVersion_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_IIpcExtensionLibraryInfo__"></a> GetVersion\(ComWrapper<IIpcExtensionLibraryInfo\>\)

Returns the version for a library

```csharp
public static string GetVersion(this ComWrapper<IIpcExtensionLibraryInfo> libraryInfoCom)
```

#### Parameters

`libraryInfoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IIpcExtensionLibraryInfo](CAMIPC.ExtensionManager.IIpcExtensionLibraryInfo.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

