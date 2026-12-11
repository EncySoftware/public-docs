# <a id="CAMAPI_DotnetHelper_ExtensionManagerHelper"></a> Class ExtensionManagerHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Static class to get instance of extension manager

```csharp
public static class ExtensionManagerHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ExtensionManagerHelper](CAMAPI.DotnetHelper.ExtensionManagerHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_ExtensionManagerHelper_AddExtension_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionManager__CAMAPI_Extensions_TStorageType_System_String_System_String_"></a> AddExtension\(ComWrapper<IExtensionManager\>, TStorageType, string, string\)

Add extension to storage, so we could modify its enabled state for this storage

```csharp
public static void AddExtension(this ComWrapper<IExtensionManager> managerCom, TStorageType storageType, string libraryPath, string extensionTypeId)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionManager](CAMAPI.Extensions.IExtensionManager.md)\>

`storageType` [TStorageType](CAMAPI.Extensions.TStorageType.md)

`libraryPath` [string](https://learn.microsoft.com/dotnet/api/system.string)

`extensionTypeId` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ExtensionManagerHelper_ApiDependencies_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionManager__"></a> ApiDependencies\(ComWrapper<IExtensionManager\>\)

Get a list of all dependent DLLs, which contain API methods

```csharp
public static ComWrapper<IListString> ApiDependencies(this ComWrapper<IExtensionManager> managerCom)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionManager](CAMAPI.Extensions.IExtensionManager.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IListString](CAMAPI.Generic.List.IListString.md)\>

### <a id="CAMAPI_DotnetHelper_ExtensionManagerHelper_ApiDependencies"></a> ApiDependencies\(\)

Get a list of all dependent DLLs, which contain API methods

```csharp
public static ComWrapper<IListString> ApiDependencies()
```

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IListString](CAMAPI.Generic.List.IListString.md)\>

### <a id="CAMAPI_DotnetHelper_ExtensionManagerHelper_ApiVersion_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionManager__"></a> ApiVersion\(ComWrapper<IExtensionManager\>\)

Get version CAMAPI.SDK, which includes all interfaces

```csharp
public static string ApiVersion(this ComWrapper<IExtensionManager> managerCom)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionManager](CAMAPI.Extensions.IExtensionManager.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ExtensionManagerHelper_ApiVersion"></a> ApiVersion\(\)

Get version CAMAPI.SDK, which includes all interfaces

```csharp
public static string ApiVersion()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ExtensionManagerHelper_CreateExtension_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionManager__System_String_"></a> CreateExtension\(ComWrapper<IExtensionManager\>, string\)

Create new instance of [IExtension](CAMAPI.Extensions.IExtension.md) by unique ident

```csharp
public static ComWrapper<IExtension> CreateExtension(this ComWrapper<IExtensionManager> managerCom, string extensionTypeId)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionManager](CAMAPI.Extensions.IExtensionManager.md)\>

`extensionTypeId` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtension](CAMAPI.Extensions.IExtension.md)\>

### <a id="CAMAPI_DotnetHelper_ExtensionManagerHelper_CreateExtensionTypeInfo_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionManager__System_String_"></a> CreateExtensionTypeInfo\(ComWrapper<IExtensionManager\>, string\)

Create an empty description of an extension of the group; cast it to the TypeInfoIID of the group to set its fields

```csharp
public static ComWrapper<IExtensionTypeInfo> CreateExtensionTypeInfo(this ComWrapper<IExtensionManager> managerCom, string groupId)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionManager](CAMAPI.Extensions.IExtensionManager.md)\>

`groupId` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionTypeInfo](CAMAPI.Extensions.IExtensionTypeInfo.md)\>

### <a id="CAMAPI_DotnetHelper_ExtensionManagerHelper_CreateExtensionVersion_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionManager__"></a> CreateExtensionVersion\(ComWrapper<IExtensionManager\>\)

Create an empty version of an extension library, to add it into a list of versions

```csharp
public static ComWrapper<ICamApiExtensionVersion> CreateExtensionVersion(this ComWrapper<IExtensionManager> managerCom)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionManager](CAMAPI.Extensions.IExtensionManager.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiExtensionVersion](CAMAPI.Extensions.ICamApiExtensionVersion.md)\>

### <a id="CAMAPI_DotnetHelper_ExtensionManagerHelper_CreateExtensionVersionList_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionManager__"></a> CreateExtensionVersionList\(ComWrapper<IExtensionManager\>\)

Create an empty list of versions of an extension library, to pass it to SetAvailableVersions

```csharp
public static ComWrapper<ICamApiExtensionVersionList> CreateExtensionVersionList(this ComWrapper<IExtensionManager> managerCom)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionManager](CAMAPI.Extensions.IExtensionManager.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiExtensionVersionList](CAMAPI.Extensions.ICamApiExtensionVersionList.md)\>

### <a id="CAMAPI_DotnetHelper_ExtensionManagerHelper_CreateExtensionsByGroups_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionManager__System_String_"></a> CreateExtensionsByGroups\(ComWrapper<IExtensionManager\>, string\)

Create new instances of extensions searching by extension groups (semicolon separated)

```csharp
public static ComWrapper<IListExtension> CreateExtensionsByGroups(this ComWrapper<IExtensionManager> managerCom, string extensionGroups)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionManager](CAMAPI.Extensions.IExtensionManager.md)\>

`extensionGroups` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IListExtension](CAMAPI.Extensions.IListExtension.md)\>

### <a id="CAMAPI_DotnetHelper_ExtensionManagerHelper_CreateLibrarySettings_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionManager__"></a> CreateLibrarySettings\(ComWrapper<IExtensionManager\>\)

Create empty content of the settings file of an extension library

```csharp
public static ComWrapper<ICamApiExtensionLibrarySettings> CreateLibrarySettings(this ComWrapper<IExtensionManager> managerCom)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionManager](CAMAPI.Extensions.IExtensionManager.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiExtensionLibrarySettings](CAMAPI.Extensions.ICamApiExtensionLibrarySettings.md)\>

### <a id="CAMAPI_DotnetHelper_ExtensionManagerHelper_FinalizeExtensions_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionManager__"></a> FinalizeExtensions\(ComWrapper<IExtensionManager\>\)

Unload all extensions during the program finalization

```csharp
public static void FinalizeExtensions(this ComWrapper<IExtensionManager> managerCom)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionManager](CAMAPI.Extensions.IExtensionManager.md)\>

### <a id="CAMAPI_DotnetHelper_ExtensionManagerHelper_FreeExtension_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionManager__System_Int64_"></a> FreeExtension\(ComWrapper<IExtensionManager\>, long\)

Unload extension by instance ID

```csharp
public static void FreeExtension(this ComWrapper<IExtensionManager> managerCom, long extensionInstanceId)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionManager](CAMAPI.Extensions.IExtensionManager.md)\>

`extensionInstanceId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="CAMAPI_DotnetHelper_ExtensionManagerHelper_FreeExtensionsByTypeId_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionManager__System_String_"></a> FreeExtensionsByTypeId\(ComWrapper<IExtensionManager\>, string\)

Unload extension by type ID

```csharp
public static void FreeExtensionsByTypeId(this ComWrapper<IExtensionManager> managerCom, string extensionTypeId)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionManager](CAMAPI.Extensions.IExtensionManager.md)\>

`extensionTypeId` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ExtensionManagerHelper_FreeLibrary_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionManager__System_String_"></a> FreeLibrary\(ComWrapper<IExtensionManager\>, string\)

Unload all extensions from specified library and unload library

```csharp
public static void FreeLibrary(this ComWrapper<IExtensionManager> managerCom, string libraryPath)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionManager](CAMAPI.Extensions.IExtensionManager.md)\>

`libraryPath` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ExtensionManagerHelper_GetExtension_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionManager__System_Int64_"></a> GetExtension\(ComWrapper<IExtensionManager\>, long\)

Return an existing instance of [IExtension](CAMAPI.Extensions.IExtension.md) by instance ID

```csharp
public static ComWrapper<IExtension> GetExtension(this ComWrapper<IExtensionManager> managerCom, long extensionInstanceId)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionManager](CAMAPI.Extensions.IExtensionManager.md)\>

`extensionInstanceId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtension](CAMAPI.Extensions.IExtension.md)\>

### <a id="CAMAPI_DotnetHelper_ExtensionManagerHelper_GetExtension_System_Int64_"></a> GetExtension\(long\)

Return an existing instance of [IExtension](CAMAPI.Extensions.IExtension.md) by instance ID

```csharp
public static ComWrapper<IExtension> GetExtension(long extensionInstanceId)
```

#### Parameters

`extensionInstanceId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtension](CAMAPI.Extensions.IExtension.md)\>

### <a id="CAMAPI_DotnetHelper_ExtensionManagerHelper_GetExtensionDisabled_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionManager__CAMAPI_Extensions_TStorageType_System_String_"></a> GetExtensionDisabled\(ComWrapper<IExtensionManager\>, TStorageType, string\)

Get information if extension is disabled for storage

```csharp
public static bool GetExtensionDisabled(this ComWrapper<IExtensionManager> managerCom, TStorageType storageType, string extensionTypeId)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionManager](CAMAPI.Extensions.IExtensionManager.md)\>

`storageType` [TStorageType](CAMAPI.Extensions.TStorageType.md)

`extensionTypeId` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_ExtensionManagerHelper_GetExtensionDisabledFinal_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionManager__System_String_"></a> GetExtensionDisabledFinal\(ComWrapper<IExtensionManager\>, string\)

Get information if extension is disabled after reading all storage

```csharp
public static bool GetExtensionDisabledFinal(this ComWrapper<IExtensionManager> managerCom, string extensionTypeId)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionManager](CAMAPI.Extensions.IExtensionManager.md)\>

`extensionTypeId` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_ExtensionManagerHelper_GetExtensionPriority_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionManager__CAMAPI_Extensions_TStorageType_System_String_"></a> GetExtensionPriority\(ComWrapper<IExtensionManager\>, TStorageType, string\)

Priority of the extension set in the storage; the priority of its description when the storage does not set it

```csharp
public static int GetExtensionPriority(this ComWrapper<IExtensionManager> managerCom, TStorageType storageType, string extensionTypeId)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionManager](CAMAPI.Extensions.IExtensionManager.md)\>

`storageType` [TStorageType](CAMAPI.Extensions.TStorageType.md)

`extensionTypeId` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_ExtensionManagerHelper_GetExtensionPriorityFinal_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionManager__System_String_"></a> GetExtensionPriorityFinal\(ComWrapper<IExtensionManager\>, string\)

Priority of the extension after reading all storages: the highest storage that sets it, else the priority of its
description. GetExtensionTypeInfos gives the extensions of a group by it, a greater priority first

```csharp
public static int GetExtensionPriorityFinal(this ComWrapper<IExtensionManager> managerCom, string extensionTypeId)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionManager](CAMAPI.Extensions.IExtensionManager.md)\>

`extensionTypeId` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_ExtensionManagerHelper_GetExtensionTypeGroup_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionManager__System_String_"></a> GetExtensionTypeGroup\(ComWrapper<IExtensionManager\>, string\)

Get extension type group info by its unique ident

```csharp
public static ComWrapper<IExtensionTypeGroup> GetExtensionTypeGroup(this ComWrapper<IExtensionManager> managerCom, string groupId)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionManager](CAMAPI.Extensions.IExtensionManager.md)\>

`groupId` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionTypeGroup](CAMAPI.Extensions.IExtensionTypeGroup.md)\>

### <a id="CAMAPI_DotnetHelper_ExtensionManagerHelper_GetExtensionTypeGroups_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionManager__"></a> GetExtensionTypeGroups\(ComWrapper<IExtensionManager\>\)

Get all available groups of extension types

```csharp
public static ComWrapper<IListString> GetExtensionTypeGroups(this ComWrapper<IExtensionManager> managerCom)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionManager](CAMAPI.Extensions.IExtensionManager.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IListString](CAMAPI.Generic.List.IListString.md)\>

### <a id="CAMAPI_DotnetHelper_ExtensionManagerHelper_GetExtensionTypeInfo_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionManager__System_String_"></a> GetExtensionTypeInfo\(ComWrapper<IExtensionManager\>, string\)

Get only extension properties, searching by its unique ident

```csharp
public static ComWrapper<IExtensionTypeInfo> GetExtensionTypeInfo(this ComWrapper<IExtensionManager> managerCom, string extensionTypeId)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionManager](CAMAPI.Extensions.IExtensionManager.md)\>

`extensionTypeId` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionTypeInfo](CAMAPI.Extensions.IExtensionTypeInfo.md)\>

### <a id="CAMAPI_DotnetHelper_ExtensionManagerHelper_GetExtensionTypeInfos_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionManager__System_String_"></a> GetExtensionTypeInfos\(ComWrapper<IExtensionManager\>, string\)

Get extension types by group of extension type

```csharp
public static ComWrapper<IListExtensionTypeInfo> GetExtensionTypeInfos(this ComWrapper<IExtensionManager> managerCom, string extensionTypeGroup)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionManager](CAMAPI.Extensions.IExtensionManager.md)\>

`extensionTypeGroup` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IListExtensionTypeInfo](CAMAPI.Extensions.IListExtensionTypeInfo.md)\>

### <a id="CAMAPI_DotnetHelper_ExtensionManagerHelper_GetExtensionTypeInfosFromLibrary_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionManager__System_String_"></a> GetExtensionTypeInfosFromLibrary\(ComWrapper<IExtensionManager\>, string\)

Get all extension properties included in library (search by DLL path)

```csharp
public static ComWrapper<IListExtensionTypeInfo> GetExtensionTypeInfosFromLibrary(this ComWrapper<IExtensionManager> managerCom, string libraryPath)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionManager](CAMAPI.Extensions.IExtensionManager.md)\>

`libraryPath` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IListExtensionTypeInfo](CAMAPI.Extensions.IListExtensionTypeInfo.md)\>

### <a id="CAMAPI_DotnetHelper_ExtensionManagerHelper_GetExtensionsByTypeId_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionManager__System_String_"></a> GetExtensionsByTypeId\(ComWrapper<IExtensionManager\>, string\)

Return list of created extensions for specified type

```csharp
public static ComWrapper<IListExtension> GetExtensionsByTypeId(this ComWrapper<IExtensionManager> managerCom, string extensionTypeId)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionManager](CAMAPI.Extensions.IExtensionManager.md)\>

`extensionTypeId` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IListExtension](CAMAPI.Extensions.IListExtension.md)\>

### <a id="CAMAPI_DotnetHelper_ExtensionManagerHelper_GetFieldInherited_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionManager__CAMAPI_Extensions_TStorageType_System_String_CAMAPI_Extensions_TStorageField_"></a> GetFieldInherited\(ComWrapper<IExtensionManager\>, TStorageType, string, TStorageField\)

Get if current value is inherited from specified storage

```csharp
public static bool GetFieldInherited(this ComWrapper<IExtensionManager> managerCom, TStorageType storageType, string entityIdent, TStorageField field)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionManager](CAMAPI.Extensions.IExtensionManager.md)\>

`storageType` [TStorageType](CAMAPI.Extensions.TStorageType.md)

`entityIdent` [string](https://learn.microsoft.com/dotnet/api/system.string)

`field` [TStorageField](CAMAPI.Extensions.TStorageField.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_ExtensionManagerHelper_GetInstance"></a> GetInstance\(\)

Get instance of extension manager from main CAM application

```csharp
public static ComWrapper<IExtensionManager> GetInstance()
```

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionManager](CAMAPI.Extensions.IExtensionManager.md)\>

### <a id="CAMAPI_DotnetHelper_ExtensionManagerHelper_GetLibrariesInfo_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionManager__"></a> GetLibrariesInfo\(ComWrapper<IExtensionManager\>\)

Get information about all registered libraries

```csharp
public static ComWrapper<IListExtensionLibraryInfo> GetLibrariesInfo(this ComWrapper<IExtensionManager> managerCom)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionManager](CAMAPI.Extensions.IExtensionManager.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IListExtensionLibraryInfo](CAMAPI.Extensions.IListExtensionLibraryInfo.md)\>

### <a id="CAMAPI_DotnetHelper_ExtensionManagerHelper_GetLibraryDisabled_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionManager__CAMAPI_Extensions_TStorageType_System_String_"></a> GetLibraryDisabled\(ComWrapper<IExtensionManager\>, TStorageType, string\)

Get information if library is disabled for storage

```csharp
public static bool GetLibraryDisabled(this ComWrapper<IExtensionManager> managerCom, TStorageType storageType, string libraryPath)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionManager](CAMAPI.Extensions.IExtensionManager.md)\>

`storageType` [TStorageType](CAMAPI.Extensions.TStorageType.md)

`libraryPath` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_ExtensionManagerHelper_GetLibraryDisabledFinal_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionManager__System_String_"></a> GetLibraryDisabledFinal\(ComWrapper<IExtensionManager\>, string\)

Get information if library is disabled after reading all storage

```csharp
public static bool GetLibraryDisabledFinal(this ComWrapper<IExtensionManager> managerCom, string libraryPath)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionManager](CAMAPI.Extensions.IExtensionManager.md)\>

`libraryPath` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_ExtensionManagerHelper_GetLibraryInfo_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionManager__System_String_"></a> GetLibraryInfo\(ComWrapper<IExtensionManager\>, string\)

Get extension library properties by unique ident of extension inside it

```csharp
public static ComWrapper<IExtensionLibraryInfo> GetLibraryInfo(this ComWrapper<IExtensionManager> managerCom, string extensionTypeId)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionManager](CAMAPI.Extensions.IExtensionManager.md)\>

`extensionTypeId` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionLibraryInfo](CAMAPI.Extensions.IExtensionLibraryInfo.md)\>

### <a id="CAMAPI_DotnetHelper_ExtensionManagerHelper_GetLibraryLoaded_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionManager__System_String_"></a> GetLibraryLoaded\(ComWrapper<IExtensionManager\>, string\)

Get information if library is loaded

```csharp
public static bool GetLibraryLoaded(this ComWrapper<IExtensionManager> managerCom, string libraryPath)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionManager](CAMAPI.Extensions.IExtensionManager.md)\>

`libraryPath` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_ExtensionManagerHelper_GetLibraryStorages_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionManager__System_String_"></a> GetLibraryStorages\(ComWrapper<IExtensionManager\>, string\)

Get all storages, where library has non-inherited values

```csharp
public static ComWrapper<IListInteger> GetLibraryStorages(this ComWrapper<IExtensionManager> managerCom, string libraryPath)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionManager](CAMAPI.Extensions.IExtensionManager.md)\>

`libraryPath` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IListInteger](CAMAPI.Generic.List.IListInteger.md)\>

### <a id="CAMAPI_DotnetHelper_ExtensionManagerHelper_GetPendingDeletionLibraries_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionManager__"></a> GetPendingDeletionLibraries\(ComWrapper<IExtensionManager\>\)

Get libraries with pending deletion (DLL was locked during UnRegisterLibrary).
Returns libraries whose _del_ cleanup artifact still exists on disk.
Stale entries (artifact already gone) are removed automatically.

```csharp
public static ComWrapper<IListExtensionLibraryInfo> GetPendingDeletionLibraries(this ComWrapper<IExtensionManager> managerCom)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionManager](CAMAPI.Extensions.IExtensionManager.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IListExtensionLibraryInfo](CAMAPI.Extensions.IListExtensionLibraryInfo.md)\>

### <a id="CAMAPI_DotnetHelper_ExtensionManagerHelper_GetSingletonExtension_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionManager__System_String_"></a> GetSingletonExtension\(ComWrapper<IExtensionManager\>, string\)

Return an extension instance when it is singleton

```csharp
public static ComWrapper<IExtension> GetSingletonExtension(this ComWrapper<IExtensionManager> managerCom, string extensionTypeId)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionManager](CAMAPI.Extensions.IExtensionManager.md)\>

`extensionTypeId` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtension](CAMAPI.Extensions.IExtension.md)\>

### <a id="CAMAPI_DotnetHelper_ExtensionManagerHelper_GetSingletonExtension_System_String_"></a> GetSingletonExtension\(string\)

Return an extension instance when it is singleton

```csharp
public static ComWrapper<IExtension> GetSingletonExtension(string extensionTypeId)
```

#### Parameters

`extensionTypeId` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtension](CAMAPI.Extensions.IExtension.md)\>

### <a id="CAMAPI_DotnetHelper_ExtensionManagerHelper_InstallFolderSupported_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionManager__"></a> InstallFolderSupported\(ComWrapper<IExtensionManager\>\)

True: RegisterLibraryFromFolder installs a library into the folder its settings file declares in install_folder

```csharp
public static bool InstallFolderSupported(this ComWrapper<IExtensionManager> managerCom)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionManager](CAMAPI.Extensions.IExtensionManager.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_ExtensionManagerHelper_Logger_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionManager__"></a> Logger\(ComWrapper<IExtensionManager\>\)

Logging object

```csharp
public static ComWrapper<IExtensionLogger> Logger(this ComWrapper<IExtensionManager> managerCom)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionManager](CAMAPI.Extensions.IExtensionManager.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionLogger](CAMAPI.Extensions.IExtensionLogger.md)\>

### <a id="CAMAPI_DotnetHelper_ExtensionManagerHelper_Logger"></a> Logger\(\)

Logging object

```csharp
public static ComWrapper<IExtensionLogger> Logger()
```

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionLogger](CAMAPI.Extensions.IExtensionLogger.md)\>

### <a id="CAMAPI_DotnetHelper_ExtensionManagerHelper_RegisterLibrary_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionManager__CAMAPI_Extensions_TStorageType_System_String_"></a> RegisterLibrary\(ComWrapper<IExtensionManager\>, TStorageType, string\)

Add a description file to storage

```csharp
public static ComWrapper<IExtensionLibraryInfo> RegisterLibrary(this ComWrapper<IExtensionManager> managerCom, TStorageType storageType, string jsonFilePath)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionManager](CAMAPI.Extensions.IExtensionManager.md)\>

`storageType` [TStorageType](CAMAPI.Extensions.TStorageType.md)

`jsonFilePath` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionLibraryInfo](CAMAPI.Extensions.IExtensionLibraryInfo.md)\>

### <a id="CAMAPI_DotnetHelper_ExtensionManagerHelper_RegisterLibraryFromFolder_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionManager__CAMAPI_Extensions_TStorageType_System_String_System_Boolean__"></a> RegisterLibraryFromFolder\(ComWrapper<IExtensionManager\>, TStorageType, string, out bool\)

Add a description file to storage

```csharp
public static ComWrapper<IExtensionLibraryInfo> RegisterLibraryFromFolder(this ComWrapper<IExtensionManager> managerCom, TStorageType storageType, string folderPath, out bool needReload)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionManager](CAMAPI.Extensions.IExtensionManager.md)\>

`storageType` [TStorageType](CAMAPI.Extensions.TStorageType.md)

`folderPath` [string](https://learn.microsoft.com/dotnet/api/system.string)

`needReload` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionLibraryInfo](CAMAPI.Extensions.IExtensionLibraryInfo.md)\>

### <a id="CAMAPI_DotnetHelper_ExtensionManagerHelper_ReloadStorage_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionManager__CAMAPI_Extensions_TStorageType_"></a> ReloadStorage\(ComWrapper<IExtensionManager\>, TStorageType\)

Re-read storage

```csharp
public static void ReloadStorage(this ComWrapper<IExtensionManager> managerCom, TStorageType storageType)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionManager](CAMAPI.Extensions.IExtensionManager.md)\>

`storageType` [TStorageType](CAMAPI.Extensions.TStorageType.md)

### <a id="CAMAPI_DotnetHelper_ExtensionManagerHelper_RemoveExtension_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionManager__CAMAPI_Extensions_TStorageType_System_String_System_String_"></a> RemoveExtension\(ComWrapper<IExtensionManager\>, TStorageType, string, string\)

Remove extension from storage, so we could not modify its enabled state for this storage

```csharp
public static void RemoveExtension(this ComWrapper<IExtensionManager> managerCom, TStorageType storageType, string libraryPath, string extensionTypeId)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionManager](CAMAPI.Extensions.IExtensionManager.md)\>

`storageType` [TStorageType](CAMAPI.Extensions.TStorageType.md)

`libraryPath` [string](https://learn.microsoft.com/dotnet/api/system.string)

`extensionTypeId` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ExtensionManagerHelper_SetAvailableVersions_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionManager__System_String_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_ICamApiExtensionVersionList__"></a> SetAvailableVersions\(ComWrapper<IExtensionManager\>, string, ComWrapper<ICamApiExtensionVersionList\>?\)

Keep a copy of the versions of the library in the extension store and save it for the current user; null removes
what was kept. Put the versions newest first: those the user can install, prereleases only when the user receives
them in the store, and the installed version. Throws when no library has the id or the file cannot be written

```csharp
public static void SetAvailableVersions(this ComWrapper<IExtensionManager> managerCom, string libraryId, ComWrapper<ICamApiExtensionVersionList>? versionsCom)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionManager](CAMAPI.Extensions.IExtensionManager.md)\>

`libraryId` [string](https://learn.microsoft.com/dotnet/api/system.string)

`versionsCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiExtensionVersionList](CAMAPI.Extensions.ICamApiExtensionVersionList.md)\>?

### <a id="CAMAPI_DotnetHelper_ExtensionManagerHelper_SetExtensionDisabled_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionManager__CAMAPI_Extensions_TStorageType_System_String_System_Boolean_"></a> SetExtensionDisabled\(ComWrapper<IExtensionManager\>, TStorageType, string, bool\)

Set extension is disabled for storage

```csharp
public static void SetExtensionDisabled(this ComWrapper<IExtensionManager> managerCom, TStorageType storageType, string extensionTypeId, bool disabled)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionManager](CAMAPI.Extensions.IExtensionManager.md)\>

`storageType` [TStorageType](CAMAPI.Extensions.TStorageType.md)

`extensionTypeId` [string](https://learn.microsoft.com/dotnet/api/system.string)

`disabled` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_ExtensionManagerHelper_SetExtensionPriority_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionManager__CAMAPI_Extensions_TStorageType_System_String_System_Int32_"></a> SetExtensionPriority\(ComWrapper<IExtensionManager\>, TStorageType, string, int\)

Set priority of the extension for storage; SetFieldInherited with sfExtensionPriority returns it to the lower
storages and the description

```csharp
public static void SetExtensionPriority(this ComWrapper<IExtensionManager> managerCom, TStorageType storageType, string extensionTypeId, int priority)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionManager](CAMAPI.Extensions.IExtensionManager.md)\>

`storageType` [TStorageType](CAMAPI.Extensions.TStorageType.md)

`extensionTypeId` [string](https://learn.microsoft.com/dotnet/api/system.string)

`priority` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_ExtensionManagerHelper_SetFieldInherited_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionManager__CAMAPI_Extensions_TStorageType_System_String_CAMAPI_Extensions_TStorageField_"></a> SetFieldInherited\(ComWrapper<IExtensionManager\>, TStorageType, string, TStorageField\)

Set if current value in specified storage should be inherited from lower storage

```csharp
public static void SetFieldInherited(this ComWrapper<IExtensionManager> managerCom, TStorageType storageType, string entityIdent, TStorageField field)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionManager](CAMAPI.Extensions.IExtensionManager.md)\>

`storageType` [TStorageType](CAMAPI.Extensions.TStorageType.md)

`entityIdent` [string](https://learn.microsoft.com/dotnet/api/system.string)

`field` [TStorageField](CAMAPI.Extensions.TStorageField.md)

### <a id="CAMAPI_DotnetHelper_ExtensionManagerHelper_SetLibraryDisabled_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionManager__CAMAPI_Extensions_TStorageType_System_String_System_Boolean_"></a> SetLibraryDisabled\(ComWrapper<IExtensionManager\>, TStorageType, string, bool\)

Set library is disabled for storage

```csharp
public static void SetLibraryDisabled(this ComWrapper<IExtensionManager> managerCom, TStorageType storageType, string libraryPath, bool disabled)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionManager](CAMAPI.Extensions.IExtensionManager.md)\>

`storageType` [TStorageType](CAMAPI.Extensions.TStorageType.md)

`libraryPath` [string](https://learn.microsoft.com/dotnet/api/system.string)

`disabled` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_ExtensionManagerHelper_UnRegisterLibrary_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionManager__System_String_"></a> UnRegisterLibrary\(ComWrapper<IExtensionManager\>, string\)

Remove description file from storage

```csharp
public static void UnRegisterLibrary(this ComWrapper<IExtensionManager> managerCom, string libraryPath)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionManager](CAMAPI.Extensions.IExtensionManager.md)\>

`libraryPath` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ExtensionManagerHelper_UpdateStamp_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionManager__"></a> UpdateStamp\(ComWrapper<IExtensionManager\>\)

Monotonically increasing stamp of the creatable extension type set.

```csharp
public static ulong UpdateStamp(this ComWrapper<IExtensionManager> managerCom)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionManager](CAMAPI.Extensions.IExtensionManager.md)\>

#### Returns

 [ulong](https://learn.microsoft.com/dotnet/api/system.uint64)

### <a id="CAMAPI_DotnetHelper_ExtensionManagerHelper_UpdateStamp"></a> UpdateStamp\(\)

Monotonically increasing stamp of the creatable extension type set.

```csharp
public static ulong UpdateStamp()
```

#### Returns

 [ulong](https://learn.microsoft.com/dotnet/api/system.uint64)

