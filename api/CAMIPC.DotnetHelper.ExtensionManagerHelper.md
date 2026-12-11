# <a id="CAMIPC_DotnetHelper_ExtensionManagerHelper"></a> Class ExtensionManagerHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper functions for [IIpcExtensionManager](CAMIPC.ExtensionManager.IIpcExtensionManager.md)

```csharp
public static class ExtensionManagerHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ExtensionManagerHelper](CAMIPC.DotnetHelper.ExtensionManagerHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_ExtensionManagerHelper_AddExtension_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_IIpcExtensionManager__CAMAPI_Extensions_TStorageType_System_String_System_String_"></a> AddExtension\(ComWrapper<IIpcExtensionManager\>, TStorageType, string, string\)

Adds an extension

```csharp
public static void AddExtension(this ComWrapper<IIpcExtensionManager> managerCom, TStorageType storageType, string libraryPath, string extensionTypeId)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IIpcExtensionManager](CAMIPC.ExtensionManager.IIpcExtensionManager.md)\>

`storageType` [TStorageType](CAMAPI.Extensions.TStorageType.md)

`libraryPath` [string](https://learn.microsoft.com/dotnet/api/system.string)

`extensionTypeId` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_ExtensionManagerHelper_CreateExtension_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_IIpcExtensionManager__System_String_"></a> CreateExtension\(ComWrapper<IIpcExtensionManager\>, string\)

Creates an extension by its unique identifier

```csharp
public static ComWrapper<IIpcExtension> CreateExtension(this ComWrapper<IIpcExtensionManager> managerCom, string extensionTypeId)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IIpcExtensionManager](CAMIPC.ExtensionManager.IIpcExtensionManager.md)\>

`extensionTypeId` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IIpcExtension](CAMIPC.ExtensionManager.IIpcExtension.md)\>

### <a id="CAMIPC_DotnetHelper_ExtensionManagerHelper_CreateExtensionTypeInfo_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_IIpcExtensionManager__System_String_"></a> CreateExtensionTypeInfo\(ComWrapper<IIpcExtensionManager\>, string\)

Create an empty description of an extension of the group; cast it to the TypeInfoIID of the group to set its fields

```csharp
public static ComWrapper<IIpcExtensionTypeInfo> CreateExtensionTypeInfo(this ComWrapper<IIpcExtensionManager> managerCom, string groupId)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IIpcExtensionManager](CAMIPC.ExtensionManager.IIpcExtensionManager.md)\>

`groupId` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IIpcExtensionTypeInfo](CAMIPC.ExtensionManager.IIpcExtensionTypeInfo.md)\>

### <a id="CAMIPC_DotnetHelper_ExtensionManagerHelper_CreateExtensionVersion_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_IIpcExtensionManager__"></a> CreateExtensionVersion\(ComWrapper<IIpcExtensionManager\>\)

Create an empty version of an extension library, to add it into a list of versions; it lives until the project
is closed

```csharp
public static ComWrapper<ICamIpcExtensionVersion> CreateExtensionVersion(this ComWrapper<IIpcExtensionManager> managerCom)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IIpcExtensionManager](CAMIPC.ExtensionManager.IIpcExtensionManager.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcExtensionVersion](CAMIPC.ExtensionManager.ICamIpcExtensionVersion.md)\>

### <a id="CAMIPC_DotnetHelper_ExtensionManagerHelper_CreateExtensionVersionList_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_IIpcExtensionManager__"></a> CreateExtensionVersionList\(ComWrapper<IIpcExtensionManager\>\)

Create an empty list of versions of an extension library, to pass it to SetAvailableVersions; it lives until the
project is closed

```csharp
public static ComWrapper<ICamIpcExtensionVersionList> CreateExtensionVersionList(this ComWrapper<IIpcExtensionManager> managerCom)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IIpcExtensionManager](CAMIPC.ExtensionManager.IIpcExtensionManager.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcExtensionVersionList](CAMIPC.ExtensionManager.ICamIpcExtensionVersionList.md)\>

### <a id="CAMIPC_DotnetHelper_ExtensionManagerHelper_CreateExtensions_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_IIpcExtensionManager__System_String_"></a> CreateExtensions\(ComWrapper<IIpcExtensionManager\>, string\)

Creates extensions by their unique identifiers

```csharp
public static ComWrapper<IIpcListExtension> CreateExtensions(this ComWrapper<IIpcExtensionManager> managerCom, string extensionTypeIds)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IIpcExtensionManager](CAMIPC.ExtensionManager.IIpcExtensionManager.md)\>

`extensionTypeIds` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IIpcListExtension](CAMIPC.ExtensionManager.IIpcListExtension.md)\>

### <a id="CAMIPC_DotnetHelper_ExtensionManagerHelper_CreateLibrarySettings_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_IIpcExtensionManager__"></a> CreateLibrarySettings\(ComWrapper<IIpcExtensionManager\>\)

Create empty content of the settings file of an extension library; it lives until the project is closed

```csharp
public static ComWrapper<ICamIpcExtensionLibrarySettings> CreateLibrarySettings(this ComWrapper<IIpcExtensionManager> managerCom)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IIpcExtensionManager](CAMIPC.ExtensionManager.IIpcExtensionManager.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcExtensionLibrarySettings](CAMIPC.ExtensionManager.ICamIpcExtensionLibrarySettings.md)\>

### <a id="CAMIPC_DotnetHelper_ExtensionManagerHelper_EnumerateExtensionTypeInfos_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_IIpcExtensionManager__System_String_"></a> EnumerateExtensionTypeInfos\(ComWrapper<IIpcExtensionManager\>, string\)

Lists all extension type infos for a group. Each item is disposed when the iterator advances.

```csharp
public static IEnumerable<ComWrapper<IIpcExtensionTypeInfo>> EnumerateExtensionTypeInfos(this ComWrapper<IIpcExtensionManager> managerCom, string group)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IIpcExtensionManager](CAMIPC.ExtensionManager.IIpcExtensionManager.md)\>

`group` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IIpcExtensionTypeInfo](CAMIPC.ExtensionManager.IIpcExtensionTypeInfo.md)\>\>

### <a id="CAMIPC_DotnetHelper_ExtensionManagerHelper_EnumerateLibraries_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_IIpcExtensionManager__"></a> EnumerateLibraries\(ComWrapper<IIpcExtensionManager\>\)

Lists all extension libraries. Each item is disposed when the iterator advances.

```csharp
public static IEnumerable<ComWrapper<IIpcExtensionLibraryInfo>> EnumerateLibraries(this ComWrapper<IIpcExtensionManager> managerCom)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IIpcExtensionManager](CAMIPC.ExtensionManager.IIpcExtensionManager.md)\>

#### Returns

 [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IIpcExtensionLibraryInfo](CAMIPC.ExtensionManager.IIpcExtensionLibraryInfo.md)\>\>

### <a id="CAMIPC_DotnetHelper_ExtensionManagerHelper_EnumeratePendingDeletionLibraries_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_IIpcExtensionManager__"></a> EnumeratePendingDeletionLibraries\(ComWrapper<IIpcExtensionManager\>\)

Lists libraries with pending deletion (DLL was locked during UnRegisterLibrary).
Each item is disposed when the iterator advances.

```csharp
public static IEnumerable<ComWrapper<IIpcExtensionLibraryInfo>> EnumeratePendingDeletionLibraries(this ComWrapper<IIpcExtensionManager> managerCom)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IIpcExtensionManager](CAMIPC.ExtensionManager.IIpcExtensionManager.md)\>

#### Returns

 [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IIpcExtensionLibraryInfo](CAMIPC.ExtensionManager.IIpcExtensionLibraryInfo.md)\>\>

### <a id="CAMIPC_DotnetHelper_ExtensionManagerHelper_EnumerateTypeGroups_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_IIpcExtensionManager__"></a> EnumerateTypeGroups\(ComWrapper<IIpcExtensionManager\>\)

Lists all extension type groups

```csharp
public static IEnumerable<string> EnumerateTypeGroups(this ComWrapper<IIpcExtensionManager> managerCom)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IIpcExtensionManager](CAMIPC.ExtensionManager.IIpcExtensionManager.md)\>

#### Returns

 [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[string](https://learn.microsoft.com/dotnet/api/system.string)\>

### <a id="CAMIPC_DotnetHelper_ExtensionManagerHelper_EnumerateTypeInfosFromLibrary_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_IIpcExtensionManager__System_String_"></a> EnumerateTypeInfosFromLibrary\(ComWrapper<IIpcExtensionManager\>, string\)

Lists all extension type infos from a library. Each item is disposed when the iterator advances.

```csharp
public static IEnumerable<ComWrapper<IIpcExtensionTypeInfo>> EnumerateTypeInfosFromLibrary(this ComWrapper<IIpcExtensionManager> managerCom, string libraryPath)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IIpcExtensionManager](CAMIPC.ExtensionManager.IIpcExtensionManager.md)\>

`libraryPath` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IIpcExtensionTypeInfo](CAMIPC.ExtensionManager.IIpcExtensionTypeInfo.md)\>\>

### <a id="CAMIPC_DotnetHelper_ExtensionManagerHelper_FreeExtension_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_IIpcExtensionManager__System_Int64_"></a> FreeExtension\(ComWrapper<IIpcExtensionManager\>, long\)

Frees the extension by its unique instance identifier

```csharp
public static void FreeExtension(this ComWrapper<IIpcExtensionManager> managerCom, long extensionInstanceId)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IIpcExtensionManager](CAMIPC.ExtensionManager.IIpcExtensionManager.md)\>

`extensionInstanceId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="CAMIPC_DotnetHelper_ExtensionManagerHelper_FreeLibrary_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_IIpcExtensionManager__System_String_"></a> FreeLibrary\(ComWrapper<IIpcExtensionManager\>, string\)

Frees the library by its path

```csharp
public static void FreeLibrary(this ComWrapper<IIpcExtensionManager> managerCom, string libraryPath)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IIpcExtensionManager](CAMIPC.ExtensionManager.IIpcExtensionManager.md)\>

`libraryPath` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_ExtensionManagerHelper_GetApiDependencies_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_IIpcExtensionManager__"></a> GetApiDependencies\(ComWrapper<IIpcExtensionManager\>\)

Reference assemblies a built macro must compile against (use for macro .NET References).

```csharp
public static IListString GetApiDependencies(this ComWrapper<IIpcExtensionManager> managerCom)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IIpcExtensionManager](CAMIPC.ExtensionManager.IIpcExtensionManager.md)\>

#### Returns

 [IListString](CAMAPI.Generic.List.IListString.md)

### <a id="CAMIPC_DotnetHelper_ExtensionManagerHelper_GetApiVersion_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_IIpcExtensionManager__"></a> GetApiVersion\(ComWrapper<IIpcExtensionManager\>\)

Current CAM Open API version (use as the macro .NET SDK version).

```csharp
public static string GetApiVersion(this ComWrapper<IIpcExtensionManager> managerCom)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IIpcExtensionManager](CAMIPC.ExtensionManager.IIpcExtensionManager.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_ExtensionManagerHelper_GetExtension_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_IIpcExtensionManager__System_Int64_"></a> GetExtension\(ComWrapper<IIpcExtensionManager\>, long\)

Returns the extension by its unique instance identifier

```csharp
public static ComWrapper<IIpcExtension> GetExtension(this ComWrapper<IIpcExtensionManager> managerCom, long extensionInstanceId)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IIpcExtensionManager](CAMIPC.ExtensionManager.IIpcExtensionManager.md)\>

`extensionInstanceId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IIpcExtension](CAMIPC.ExtensionManager.IIpcExtension.md)\>

### <a id="CAMIPC_DotnetHelper_ExtensionManagerHelper_GetExtensionDisabled_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_IIpcExtensionManager__CAMAPI_Extensions_TStorageType_System_String_"></a> GetExtensionDisabled\(ComWrapper<IIpcExtensionManager\>, TStorageType, string\)

Returns whether the extension is disabled

```csharp
public static bool GetExtensionDisabled(this ComWrapper<IIpcExtensionManager> managerCom, TStorageType storageType, string extensionIdent)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IIpcExtensionManager](CAMIPC.ExtensionManager.IIpcExtensionManager.md)\>

`storageType` [TStorageType](CAMAPI.Extensions.TStorageType.md)

`extensionIdent` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_ExtensionManagerHelper_GetExtensionSetting_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_IIpcExtensionManager__System_String_System_String_"></a> GetExtensionSetting\(ComWrapper<IIpcExtensionManager\>, string, string\)

Effective value of an extension setting, resolved across storage levels then manifest default.
Returns null when nothing defines the key.

```csharp
public static string? GetExtensionSetting(this ComWrapper<IIpcExtensionManager> managerCom, string extensionTypeId, string key)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IIpcExtensionManager](CAMIPC.ExtensionManager.IIpcExtensionManager.md)\>

`extensionTypeId` [string](https://learn.microsoft.com/dotnet/api/system.string)

`key` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)?

### <a id="CAMIPC_DotnetHelper_ExtensionManagerHelper_GetExtensionSettingKeys_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_IIpcExtensionManager__System_String_"></a> GetExtensionSettingKeys\(ComWrapper<IIpcExtensionManager\>, string\)

Keys of an extension's settings, unioned across all levels and manifest defaults (raw list wrapper).

```csharp
public static ComWrapper<IListString> GetExtensionSettingKeys(this ComWrapper<IIpcExtensionManager> managerCom, string extensionTypeId)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IIpcExtensionManager](CAMIPC.ExtensionManager.IIpcExtensionManager.md)\>

`extensionTypeId` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IListString](CAMAPI.Generic.List.IListString.md)\>

### <a id="CAMIPC_DotnetHelper_ExtensionManagerHelper_GetExtensionSettingSourceLevel_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_IIpcExtensionManager__System_String_System_String_System_Boolean__System_Boolean__"></a> GetExtensionSettingSourceLevel\(ComWrapper<IIpcExtensionManager\>, string, string, out bool, out bool\)

Storage level that supplies the effective value of a setting (for an "inherited from level X"
indicator). found=false when nothing defines the key; fromDefault=true when the value comes
from the manifest default, in which case the returned level is meaningless.

```csharp
public static TStorageType GetExtensionSettingSourceLevel(this ComWrapper<IIpcExtensionManager> managerCom, string extensionTypeId, string key, out bool found, out bool fromDefault)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IIpcExtensionManager](CAMIPC.ExtensionManager.IIpcExtensionManager.md)\>

`extensionTypeId` [string](https://learn.microsoft.com/dotnet/api/system.string)

`key` [string](https://learn.microsoft.com/dotnet/api/system.string)

`found` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`fromDefault` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

#### Returns

 [TStorageType](CAMAPI.Extensions.TStorageType.md)

### <a id="CAMIPC_DotnetHelper_ExtensionManagerHelper_GetExtensionTypeGroup_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_IIpcExtensionManager__System_String_"></a> GetExtensionTypeGroup\(ComWrapper<IIpcExtensionManager\>, string\)

Returns the group info by its unique ident

```csharp
public static ComWrapper<IIpcExtensionTypeGroup> GetExtensionTypeGroup(this ComWrapper<IIpcExtensionManager> managerCom, string groupId)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IIpcExtensionManager](CAMIPC.ExtensionManager.IIpcExtensionManager.md)\>

`groupId` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IIpcExtensionTypeGroup](CAMIPC.ExtensionManager.IIpcExtensionTypeGroup.md)\>

### <a id="CAMIPC_DotnetHelper_ExtensionManagerHelper_GetExtensionTypeGroups_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_IIpcExtensionManager__"></a> GetExtensionTypeGroups\(ComWrapper<IIpcExtensionManager\>\)

Returns the list of extension type groups (raw list wrapper)

```csharp
public static ComWrapper<IListString> GetExtensionTypeGroups(this ComWrapper<IIpcExtensionManager> managerCom)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IIpcExtensionManager](CAMIPC.ExtensionManager.IIpcExtensionManager.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IListString](CAMAPI.Generic.List.IListString.md)\>

### <a id="CAMIPC_DotnetHelper_ExtensionManagerHelper_GetExtensionTypeInfo_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_IIpcExtensionManager__System_String_"></a> GetExtensionTypeInfo\(ComWrapper<IIpcExtensionManager\>, string\)

Returns the extension type info by its unique identifier

```csharp
public static ComWrapper<IIpcExtensionTypeInfo> GetExtensionTypeInfo(this ComWrapper<IIpcExtensionManager> managerCom, string extensionTypeId)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IIpcExtensionManager](CAMIPC.ExtensionManager.IIpcExtensionManager.md)\>

`extensionTypeId` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IIpcExtensionTypeInfo](CAMIPC.ExtensionManager.IIpcExtensionTypeInfo.md)\>

### <a id="CAMIPC_DotnetHelper_ExtensionManagerHelper_GetExtensionTypeInfos_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_IIpcExtensionManager__System_String_"></a> GetExtensionTypeInfos\(ComWrapper<IIpcExtensionManager\>, string\)

Returns the list of extension type infos for a group (raw list wrapper)

```csharp
public static ComWrapper<IIpcListExtensionTypeInfo> GetExtensionTypeInfos(this ComWrapper<IIpcExtensionManager> managerCom, string group)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IIpcExtensionManager](CAMIPC.ExtensionManager.IIpcExtensionManager.md)\>

`group` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IIpcListExtensionTypeInfo](CAMIPC.ExtensionManager.IIpcListExtensionTypeInfo.md)\>

### <a id="CAMIPC_DotnetHelper_ExtensionManagerHelper_GetExtensionTypeInfosFromLibrary_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_IIpcExtensionManager__System_String_"></a> GetExtensionTypeInfosFromLibrary\(ComWrapper<IIpcExtensionManager\>, string\)

Returns the list of extension type infos from a library (raw list wrapper)

```csharp
public static ComWrapper<IIpcListExtensionTypeInfo> GetExtensionTypeInfosFromLibrary(this ComWrapper<IIpcExtensionManager> managerCom, string libraryPath)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IIpcExtensionManager](CAMIPC.ExtensionManager.IIpcExtensionManager.md)\>

`libraryPath` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IIpcListExtensionTypeInfo](CAMIPC.ExtensionManager.IIpcListExtensionTypeInfo.md)\>

### <a id="CAMIPC_DotnetHelper_ExtensionManagerHelper_GetFieldInherited_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_IIpcExtensionManager__CAMAPI_Extensions_TStorageType_System_String_CAMAPI_Extensions_TStorageField_"></a> GetFieldInherited\(ComWrapper<IIpcExtensionManager\>, TStorageType, string, TStorageField\)

Returns whether the field is inherited

```csharp
public static bool GetFieldInherited(this ComWrapper<IIpcExtensionManager> managerCom, TStorageType storageType, string entityIdent, TStorageField field)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IIpcExtensionManager](CAMIPC.ExtensionManager.IIpcExtensionManager.md)\>

`storageType` [TStorageType](CAMAPI.Extensions.TStorageType.md)

`entityIdent` [string](https://learn.microsoft.com/dotnet/api/system.string)

`field` [TStorageField](CAMAPI.Extensions.TStorageField.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_ExtensionManagerHelper_GetInstanceId_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_IIpcExtensionManager__"></a> GetInstanceId\(ComWrapper<IIpcExtensionManager\>\)

Get unique identifier of current instance

```csharp
public static string GetInstanceId(this ComWrapper<IIpcExtensionManager> managerCom)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IIpcExtensionManager](CAMIPC.ExtensionManager.IIpcExtensionManager.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_ExtensionManagerHelper_GetLibrariesInfo_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_IIpcExtensionManager__"></a> GetLibrariesInfo\(ComWrapper<IIpcExtensionManager\>\)

Returns the list of libraries (raw list wrapper)

```csharp
public static ComWrapper<IIpcListExtensionLibraryInfo> GetLibrariesInfo(this ComWrapper<IIpcExtensionManager> managerCom)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IIpcExtensionManager](CAMIPC.ExtensionManager.IIpcExtensionManager.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IIpcListExtensionLibraryInfo](CAMIPC.ExtensionManager.IIpcListExtensionLibraryInfo.md)\>

### <a id="CAMIPC_DotnetHelper_ExtensionManagerHelper_GetLibraryDisabled_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_IIpcExtensionManager__CAMAPI_Extensions_TStorageType_System_String_"></a> GetLibraryDisabled\(ComWrapper<IIpcExtensionManager\>, TStorageType, string\)

Returns whether the library is disabled

```csharp
public static bool GetLibraryDisabled(this ComWrapper<IIpcExtensionManager> managerCom, TStorageType storageType, string libraryPath)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IIpcExtensionManager](CAMIPC.ExtensionManager.IIpcExtensionManager.md)\>

`storageType` [TStorageType](CAMAPI.Extensions.TStorageType.md)

`libraryPath` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_ExtensionManagerHelper_GetLibraryInfo_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_IIpcExtensionManager__System_String_"></a> GetLibraryInfo\(ComWrapper<IIpcExtensionManager\>, string\)

Get extension library properties by unique ident of extension inside it

```csharp
public static ComWrapper<IIpcExtensionLibraryInfo> GetLibraryInfo(this ComWrapper<IIpcExtensionManager> managerCom, string extensionTypeId)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IIpcExtensionManager](CAMIPC.ExtensionManager.IIpcExtensionManager.md)\>

`extensionTypeId` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IIpcExtensionLibraryInfo](CAMIPC.ExtensionManager.IIpcExtensionLibraryInfo.md)\>

### <a id="CAMIPC_DotnetHelper_ExtensionManagerHelper_GetLibraryLoaded_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_IIpcExtensionManager__System_String_"></a> GetLibraryLoaded\(ComWrapper<IIpcExtensionManager\>, string\)

Returns whether the library is loaded

```csharp
public static bool GetLibraryLoaded(this ComWrapper<IIpcExtensionManager> managerCom, string libraryPath)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IIpcExtensionManager](CAMIPC.ExtensionManager.IIpcExtensionManager.md)\>

`libraryPath` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_ExtensionManagerHelper_GetLibraryStorages_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_IIpcExtensionManager__System_String_"></a> GetLibraryStorages\(ComWrapper<IIpcExtensionManager\>, string\)

Get all storages, where a library has non-inherited values

```csharp
public static ComWrapper<IListInteger> GetLibraryStorages(this ComWrapper<IIpcExtensionManager> managerCom, string libraryPath)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IIpcExtensionManager](CAMIPC.ExtensionManager.IIpcExtensionManager.md)\>

`libraryPath` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IListInteger](CAMAPI.Generic.List.IListInteger.md)\>

### <a id="CAMIPC_DotnetHelper_ExtensionManagerHelper_RegisterLibrary_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_IIpcExtensionManager__CAMAPI_Extensions_TStorageType_System_String_"></a> RegisterLibrary\(ComWrapper<IIpcExtensionManager\>, TStorageType, string\)

Registers a library

```csharp
public static ComWrapper<IIpcExtensionLibraryInfo> RegisterLibrary(this ComWrapper<IIpcExtensionManager> managerCom, TStorageType storageType, string descriptionFilePath)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IIpcExtensionManager](CAMIPC.ExtensionManager.IIpcExtensionManager.md)\>

`storageType` [TStorageType](CAMAPI.Extensions.TStorageType.md)

`descriptionFilePath` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IIpcExtensionLibraryInfo](CAMIPC.ExtensionManager.IIpcExtensionLibraryInfo.md)\>

### <a id="CAMIPC_DotnetHelper_ExtensionManagerHelper_RegisterLibraryFromFolder_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_IIpcExtensionManager__CAMAPI_Extensions_TStorageType_System_String_System_Boolean__"></a> RegisterLibraryFromFolder\(ComWrapper<IIpcExtensionManager\>, TStorageType, string, out bool\)

Registers a library from folder

```csharp
public static ComWrapper<IIpcExtensionLibraryInfo> RegisterLibraryFromFolder(this ComWrapper<IIpcExtensionManager> managerCom, TStorageType storageType, string folderPath, out bool needReload)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IIpcExtensionManager](CAMIPC.ExtensionManager.IIpcExtensionManager.md)\>

`storageType` [TStorageType](CAMAPI.Extensions.TStorageType.md)

`folderPath` [string](https://learn.microsoft.com/dotnet/api/system.string)

`needReload` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IIpcExtensionLibraryInfo](CAMIPC.ExtensionManager.IIpcExtensionLibraryInfo.md)\>

### <a id="CAMIPC_DotnetHelper_ExtensionManagerHelper_ReloadStorage_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_IIpcExtensionManager__CAMAPI_Extensions_TStorageType_"></a> ReloadStorage\(ComWrapper<IIpcExtensionManager\>, TStorageType\)

Reloads a storage

```csharp
public static void ReloadStorage(this ComWrapper<IIpcExtensionManager> managerCom, TStorageType storageType)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IIpcExtensionManager](CAMIPC.ExtensionManager.IIpcExtensionManager.md)\>

`storageType` [TStorageType](CAMAPI.Extensions.TStorageType.md)

### <a id="CAMIPC_DotnetHelper_ExtensionManagerHelper_RemoveExtension_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_IIpcExtensionManager__CAMAPI_Extensions_TStorageType_System_String_System_String_"></a> RemoveExtension\(ComWrapper<IIpcExtensionManager\>, TStorageType, string, string\)

Removes an extension

```csharp
public static void RemoveExtension(this ComWrapper<IIpcExtensionManager> managerCom, TStorageType storageType, string libraryPath, string extensionTypeId)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IIpcExtensionManager](CAMIPC.ExtensionManager.IIpcExtensionManager.md)\>

`storageType` [TStorageType](CAMAPI.Extensions.TStorageType.md)

`libraryPath` [string](https://learn.microsoft.com/dotnet/api/system.string)

`extensionTypeId` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_ExtensionManagerHelper_RemoveExtensionSetting_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_IIpcExtensionManager__CAMAPI_Extensions_TStorageType_System_String_System_String_"></a> RemoveExtensionSetting\(ComWrapper<IIpcExtensionManager\>, TStorageType, string, string\)

Removes an extension setting from one storage level.

```csharp
public static void RemoveExtensionSetting(this ComWrapper<IIpcExtensionManager> managerCom, TStorageType storageType, string extensionTypeId, string key)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IIpcExtensionManager](CAMIPC.ExtensionManager.IIpcExtensionManager.md)\>

`storageType` [TStorageType](CAMAPI.Extensions.TStorageType.md)

`extensionTypeId` [string](https://learn.microsoft.com/dotnet/api/system.string)

`key` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_ExtensionManagerHelper_SetAvailableVersions_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_IIpcExtensionManager__System_String_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_ICamIpcExtensionVersionList__"></a> SetAvailableVersions\(ComWrapper<IIpcExtensionManager\>, string, ComWrapper<ICamIpcExtensionVersionList\>?\)

Keep a copy of the versions of the library in the extension store and save it for the current user; null removes
what was kept. Put the versions newest first: those the user can install, prereleases only when the user receives
them in the store, and the installed version. Throws when no library has the id or the file cannot be written

```csharp
public static void SetAvailableVersions(this ComWrapper<IIpcExtensionManager> managerCom, string libraryId, ComWrapper<ICamIpcExtensionVersionList>? versionsCom)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IIpcExtensionManager](CAMIPC.ExtensionManager.IIpcExtensionManager.md)\>

`libraryId` [string](https://learn.microsoft.com/dotnet/api/system.string)

`versionsCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcExtensionVersionList](CAMIPC.ExtensionManager.ICamIpcExtensionVersionList.md)\>?

### <a id="CAMIPC_DotnetHelper_ExtensionManagerHelper_SetExtensionDisabled_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_IIpcExtensionManager__CAMAPI_Extensions_TStorageType_System_String_System_Boolean_"></a> SetExtensionDisabled\(ComWrapper<IIpcExtensionManager\>, TStorageType, string, bool\)

Sets whether the extension is disabled

```csharp
public static void SetExtensionDisabled(this ComWrapper<IIpcExtensionManager> managerCom, TStorageType storageType, string extensionTypeId, bool disabled)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IIpcExtensionManager](CAMIPC.ExtensionManager.IIpcExtensionManager.md)\>

`storageType` [TStorageType](CAMAPI.Extensions.TStorageType.md)

`extensionTypeId` [string](https://learn.microsoft.com/dotnet/api/system.string)

`disabled` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_ExtensionManagerHelper_SetExtensionSetting_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_IIpcExtensionManager__CAMAPI_Extensions_TStorageType_System_String_System_String_System_String_"></a> SetExtensionSetting\(ComWrapper<IIpcExtensionManager\>, TStorageType, string, string, string\)

Writes an extension setting into one storage level (secret keys stay in-session only).

```csharp
public static void SetExtensionSetting(this ComWrapper<IIpcExtensionManager> managerCom, TStorageType storageType, string extensionTypeId, string key, string value)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IIpcExtensionManager](CAMIPC.ExtensionManager.IIpcExtensionManager.md)\>

`storageType` [TStorageType](CAMAPI.Extensions.TStorageType.md)

`extensionTypeId` [string](https://learn.microsoft.com/dotnet/api/system.string)

`key` [string](https://learn.microsoft.com/dotnet/api/system.string)

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_ExtensionManagerHelper_SetFieldInherited_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_IIpcExtensionManager__CAMAPI_Extensions_TStorageType_System_String_CAMAPI_Extensions_TStorageField_"></a> SetFieldInherited\(ComWrapper<IIpcExtensionManager\>, TStorageType, string, TStorageField\)

Sets whether the field is inherited

```csharp
public static void SetFieldInherited(this ComWrapper<IIpcExtensionManager> managerCom, TStorageType storageType, string entityIdent, TStorageField field)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IIpcExtensionManager](CAMIPC.ExtensionManager.IIpcExtensionManager.md)\>

`storageType` [TStorageType](CAMAPI.Extensions.TStorageType.md)

`entityIdent` [string](https://learn.microsoft.com/dotnet/api/system.string)

`field` [TStorageField](CAMAPI.Extensions.TStorageField.md)

### <a id="CAMIPC_DotnetHelper_ExtensionManagerHelper_SetLibraryDisabled_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_IIpcExtensionManager__CAMAPI_Extensions_TStorageType_System_String_System_Boolean_"></a> SetLibraryDisabled\(ComWrapper<IIpcExtensionManager\>, TStorageType, string, bool\)

Sets whether the library is disabled

```csharp
public static void SetLibraryDisabled(this ComWrapper<IIpcExtensionManager> managerCom, TStorageType storageType, string libraryPath, bool disabled)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IIpcExtensionManager](CAMIPC.ExtensionManager.IIpcExtensionManager.md)\>

`storageType` [TStorageType](CAMAPI.Extensions.TStorageType.md)

`libraryPath` [string](https://learn.microsoft.com/dotnet/api/system.string)

`disabled` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_ExtensionManagerHelper_UnRegisterLibrary_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_IIpcExtensionManager__System_String_"></a> UnRegisterLibrary\(ComWrapper<IIpcExtensionManager\>, string\)

Unregisters a library

```csharp
public static void UnRegisterLibrary(this ComWrapper<IIpcExtensionManager> managerCom, string libraryPath)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IIpcExtensionManager](CAMIPC.ExtensionManager.IIpcExtensionManager.md)\>

`libraryPath` [string](https://learn.microsoft.com/dotnet/api/system.string)

