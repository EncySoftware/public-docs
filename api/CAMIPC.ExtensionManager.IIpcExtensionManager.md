# <a id="CAMIPC_ExtensionManager_IIpcExtensionManager"></a> Interface IIpcExtensionManager

Namespace: [CAMIPC.ExtensionManager](CAMIPC.ExtensionManager.md)  
Assembly: CAMIPC.ExtensionManager.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("E3D507C1-0299-4211-AA6D-20CB3489F0EA")]
public interface IIpcExtensionManager
```

## Methods

### <a id="CAMIPC_ExtensionManager_IIpcExtensionManager_AddExtension_CAMAPI_Extensions_TStorageType_System_String_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> AddExtension\(TStorageType, string, string, ref TExecuteContext\)

```csharp
void AddExtension(TStorageType StorageType, string LibraryPath, string ExtensionTypeId, ref TExecuteContext ExecuteContext)
```

#### Parameters

`StorageType` [TStorageType](CAMAPI.Extensions.TStorageType.md)

`LibraryPath` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExtensionTypeId` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ExtensionManager_IIpcExtensionManager_CreateExtension_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> CreateExtension\(string, ref TExecuteContext\)

```csharp
IIpcExtension CreateExtension(string ExtensionTypeId, ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExtensionTypeId` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [IIpcExtension](CAMIPC.ExtensionManager.IIpcExtension.md)

### <a id="CAMIPC_ExtensionManager_IIpcExtensionManager_CreateExtensionTypeInfo_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> CreateExtensionTypeInfo\(string, ref TExecuteContext\)

```csharp
IIpcExtensionTypeInfo CreateExtensionTypeInfo(string ExtensionTypeGroupId, ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExtensionTypeGroupId` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [IIpcExtensionTypeInfo](CAMIPC.ExtensionManager.IIpcExtensionTypeInfo.md)

### <a id="CAMIPC_ExtensionManager_IIpcExtensionManager_CreateExtensionVersion_CAMIPC_ExecuteContext_TExecuteContext__"></a> CreateExtensionVersion\(ref TExecuteContext\)

```csharp
ICamIpcExtensionVersion CreateExtensionVersion(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcExtensionVersion](CAMIPC.ExtensionManager.ICamIpcExtensionVersion.md)

### <a id="CAMIPC_ExtensionManager_IIpcExtensionManager_CreateExtensionVersionList_CAMIPC_ExecuteContext_TExecuteContext__"></a> CreateExtensionVersionList\(ref TExecuteContext\)

```csharp
ICamIpcExtensionVersionList CreateExtensionVersionList(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcExtensionVersionList](CAMIPC.ExtensionManager.ICamIpcExtensionVersionList.md)

### <a id="CAMIPC_ExtensionManager_IIpcExtensionManager_CreateExtensions_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> CreateExtensions\(string, ref TExecuteContext\)

```csharp
IIpcListExtension CreateExtensions(string ExtensionTypeIds, ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExtensionTypeIds` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [IIpcListExtension](CAMIPC.ExtensionManager.IIpcListExtension.md)

### <a id="CAMIPC_ExtensionManager_IIpcExtensionManager_CreateLibrarySettings_CAMIPC_ExecuteContext_TExecuteContext__"></a> CreateLibrarySettings\(ref TExecuteContext\)

```csharp
ICamIpcExtensionLibrarySettings CreateLibrarySettings(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcExtensionLibrarySettings](CAMIPC.ExtensionManager.ICamIpcExtensionLibrarySettings.md)

### <a id="CAMIPC_ExtensionManager_IIpcExtensionManager_FreeExtension_System_Int64_CAMIPC_ExecuteContext_TExecuteContext__"></a> FreeExtension\(long, ref TExecuteContext\)

```csharp
void FreeExtension(long ExtensionInstanceId, ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExtensionInstanceId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ExtensionManager_IIpcExtensionManager_FreeLibrary_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> FreeLibrary\(string, ref TExecuteContext\)

```csharp
void FreeLibrary(string LibraryPath, ref TExecuteContext ExecuteContext)
```

#### Parameters

`LibraryPath` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ExtensionManager_IIpcExtensionManager_GetApiDependencies_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetApiDependencies\(ref TExecuteContext\)

```csharp
IListString GetApiDependencies(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [IListString](CAMAPI.Generic.List.IListString.md)

### <a id="CAMIPC_ExtensionManager_IIpcExtensionManager_GetApiVersion_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetApiVersion\(ref TExecuteContext\)

```csharp
string GetApiVersion(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ExtensionManager_IIpcExtensionManager_GetExtension_System_Int64_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetExtension\(long, ref TExecuteContext\)

```csharp
IIpcExtension GetExtension(long ExtensionInstanceId, ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExtensionInstanceId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [IIpcExtension](CAMIPC.ExtensionManager.IIpcExtension.md)

### <a id="CAMIPC_ExtensionManager_IIpcExtensionManager_GetExtensionDisabled_CAMAPI_Extensions_TStorageType_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetExtensionDisabled\(TStorageType, string, ref TExecuteContext\)

```csharp
bool GetExtensionDisabled(TStorageType StorageType, string ExtensionIdent, ref TExecuteContext ExecuteContext)
```

#### Parameters

`StorageType` [TStorageType](CAMAPI.Extensions.TStorageType.md)

`ExtensionIdent` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ExtensionManager_IIpcExtensionManager_GetExtensionSetting_System_String_System_String_System_Boolean__CAMIPC_ExecuteContext_TExecuteContext__"></a> GetExtensionSetting\(string, string, out bool, ref TExecuteContext\)

```csharp
string GetExtensionSetting(string ExtensionTypeId, string Key, out bool found, ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExtensionTypeId` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Key` [string](https://learn.microsoft.com/dotnet/api/system.string)

`found` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ExtensionManager_IIpcExtensionManager_GetExtensionSettingKeys_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetExtensionSettingKeys\(string, ref TExecuteContext\)

```csharp
IListString GetExtensionSettingKeys(string ExtensionTypeId, ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExtensionTypeId` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [IListString](CAMAPI.Generic.List.IListString.md)

### <a id="CAMIPC_ExtensionManager_IIpcExtensionManager_GetExtensionSettingSourceLevel_System_String_System_String_System_Boolean__System_Boolean__CAMIPC_ExecuteContext_TExecuteContext__"></a> GetExtensionSettingSourceLevel\(string, string, out bool, out bool, ref TExecuteContext\)

```csharp
TStorageType GetExtensionSettingSourceLevel(string ExtensionTypeId, string Key, out bool found, out bool fromDefault, ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExtensionTypeId` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Key` [string](https://learn.microsoft.com/dotnet/api/system.string)

`found` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`fromDefault` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [TStorageType](CAMAPI.Extensions.TStorageType.md)

### <a id="CAMIPC_ExtensionManager_IIpcExtensionManager_GetExtensionTypeGroup_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetExtensionTypeGroup\(string, ref TExecuteContext\)

```csharp
IIpcExtensionTypeGroup GetExtensionTypeGroup(string ExtensionTypeGroupId, ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExtensionTypeGroupId` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [IIpcExtensionTypeGroup](CAMIPC.ExtensionManager.IIpcExtensionTypeGroup.md)

### <a id="CAMIPC_ExtensionManager_IIpcExtensionManager_GetExtensionTypeGroups_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetExtensionTypeGroups\(ref TExecuteContext\)

```csharp
IListString GetExtensionTypeGroups(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [IListString](CAMAPI.Generic.List.IListString.md)

### <a id="CAMIPC_ExtensionManager_IIpcExtensionManager_GetExtensionTypeInfo_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetExtensionTypeInfo\(string, ref TExecuteContext\)

```csharp
IIpcExtensionTypeInfo GetExtensionTypeInfo(string ExtensionTypeId, ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExtensionTypeId` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [IIpcExtensionTypeInfo](CAMIPC.ExtensionManager.IIpcExtensionTypeInfo.md)

### <a id="CAMIPC_ExtensionManager_IIpcExtensionManager_GetExtensionTypeInfos_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetExtensionTypeInfos\(string, ref TExecuteContext\)

```csharp
IIpcListExtensionTypeInfo GetExtensionTypeInfos(string ExtensionTypeGroup, ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExtensionTypeGroup` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [IIpcListExtensionTypeInfo](CAMIPC.ExtensionManager.IIpcListExtensionTypeInfo.md)

### <a id="CAMIPC_ExtensionManager_IIpcExtensionManager_GetExtensionTypeInfosFromLibrary_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetExtensionTypeInfosFromLibrary\(string, ref TExecuteContext\)

```csharp
IIpcListExtensionTypeInfo GetExtensionTypeInfosFromLibrary(string LibraryPath, ref TExecuteContext ExecuteContext)
```

#### Parameters

`LibraryPath` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [IIpcListExtensionTypeInfo](CAMIPC.ExtensionManager.IIpcListExtensionTypeInfo.md)

### <a id="CAMIPC_ExtensionManager_IIpcExtensionManager_GetFieldInherited_CAMAPI_Extensions_TStorageType_System_String_CAMAPI_Extensions_TStorageField_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetFieldInherited\(TStorageType, string, TStorageField, ref TExecuteContext\)

```csharp
bool GetFieldInherited(TStorageType StorageType, string EntityIdent, TStorageField field, ref TExecuteContext ExecuteContext)
```

#### Parameters

`StorageType` [TStorageType](CAMAPI.Extensions.TStorageType.md)

`EntityIdent` [string](https://learn.microsoft.com/dotnet/api/system.string)

`field` [TStorageField](CAMAPI.Extensions.TStorageField.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ExtensionManager_IIpcExtensionManager_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ExtensionManager_IIpcExtensionManager_GetLibrariesInfo"></a> GetLibrariesInfo\(\)

```csharp
IIpcListExtensionLibraryInfo GetLibrariesInfo()
```

#### Returns

 [IIpcListExtensionLibraryInfo](CAMIPC.ExtensionManager.IIpcListExtensionLibraryInfo.md)

### <a id="CAMIPC_ExtensionManager_IIpcExtensionManager_GetLibraryDisabled_CAMAPI_Extensions_TStorageType_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetLibraryDisabled\(TStorageType, string, ref TExecuteContext\)

```csharp
bool GetLibraryDisabled(TStorageType StorageType, string LibraryPath, ref TExecuteContext ExecuteContext)
```

#### Parameters

`StorageType` [TStorageType](CAMAPI.Extensions.TStorageType.md)

`LibraryPath` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ExtensionManager_IIpcExtensionManager_GetLibraryInfo_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetLibraryInfo\(string, ref TExecuteContext\)

```csharp
IIpcExtensionLibraryInfo GetLibraryInfo(string ExtensionTypeId, ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExtensionTypeId` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [IIpcExtensionLibraryInfo](CAMIPC.ExtensionManager.IIpcExtensionLibraryInfo.md)

### <a id="CAMIPC_ExtensionManager_IIpcExtensionManager_GetLibraryLoaded_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetLibraryLoaded\(string, ref TExecuteContext\)

```csharp
bool GetLibraryLoaded(string LibraryPath, ref TExecuteContext ExecuteContext)
```

#### Parameters

`LibraryPath` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ExtensionManager_IIpcExtensionManager_GetLibraryStorages_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetLibraryStorages\(string, ref TExecuteContext\)

```csharp
IListInteger GetLibraryStorages(string LibraryPath, ref TExecuteContext ExecuteContext)
```

#### Parameters

`LibraryPath` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [IListInteger](CAMAPI.Generic.List.IListInteger.md)

### <a id="CAMIPC_ExtensionManager_IIpcExtensionManager_GetPendingDeletionLibraries"></a> GetPendingDeletionLibraries\(\)

```csharp
IIpcListExtensionLibraryInfo GetPendingDeletionLibraries()
```

#### Returns

 [IIpcListExtensionLibraryInfo](CAMIPC.ExtensionManager.IIpcListExtensionLibraryInfo.md)

### <a id="CAMIPC_ExtensionManager_IIpcExtensionManager_GetSingletonExtension_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetSingletonExtension\(string, ref TExecuteContext\)

```csharp
IIpcExtension GetSingletonExtension(string ExtensionTypeId, ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExtensionTypeId` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [IIpcExtension](CAMIPC.ExtensionManager.IIpcExtension.md)

### <a id="CAMIPC_ExtensionManager_IIpcExtensionManager_RegisterLibrary_CAMAPI_Extensions_TStorageType_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> RegisterLibrary\(TStorageType, string, ref TExecuteContext\)

```csharp
IIpcExtensionLibraryInfo RegisterLibrary(TStorageType StorageType, string DescriptionFilePath, ref TExecuteContext ExecuteContext)
```

#### Parameters

`StorageType` [TStorageType](CAMAPI.Extensions.TStorageType.md)

`DescriptionFilePath` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [IIpcExtensionLibraryInfo](CAMIPC.ExtensionManager.IIpcExtensionLibraryInfo.md)

### <a id="CAMIPC_ExtensionManager_IIpcExtensionManager_RegisterLibraryFromFolder_CAMAPI_Extensions_TStorageType_System_String_System_Boolean__CAMIPC_ExecuteContext_TExecuteContext__"></a> RegisterLibraryFromFolder\(TStorageType, string, out bool, ref TExecuteContext\)

```csharp
IIpcExtensionLibraryInfo RegisterLibraryFromFolder(TStorageType StorageType, string FolderPath, out bool needReload, ref TExecuteContext ExecuteContext)
```

#### Parameters

`StorageType` [TStorageType](CAMAPI.Extensions.TStorageType.md)

`FolderPath` [string](https://learn.microsoft.com/dotnet/api/system.string)

`needReload` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [IIpcExtensionLibraryInfo](CAMIPC.ExtensionManager.IIpcExtensionLibraryInfo.md)

### <a id="CAMIPC_ExtensionManager_IIpcExtensionManager_ReloadStorage_CAMAPI_Extensions_TStorageType_CAMIPC_ExecuteContext_TExecuteContext__"></a> ReloadStorage\(TStorageType, ref TExecuteContext\)

```csharp
void ReloadStorage(TStorageType StorageType, ref TExecuteContext ExecuteContext)
```

#### Parameters

`StorageType` [TStorageType](CAMAPI.Extensions.TStorageType.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ExtensionManager_IIpcExtensionManager_RemoveExtension_CAMAPI_Extensions_TStorageType_System_String_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> RemoveExtension\(TStorageType, string, string, ref TExecuteContext\)

```csharp
void RemoveExtension(TStorageType StorageType, string LibraryPath, string ExtensionTypeId, ref TExecuteContext ExecuteContext)
```

#### Parameters

`StorageType` [TStorageType](CAMAPI.Extensions.TStorageType.md)

`LibraryPath` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExtensionTypeId` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ExtensionManager_IIpcExtensionManager_RemoveExtensionSetting_CAMAPI_Extensions_TStorageType_System_String_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> RemoveExtensionSetting\(TStorageType, string, string, ref TExecuteContext\)

```csharp
void RemoveExtensionSetting(TStorageType StorageType, string ExtensionTypeId, string Key, ref TExecuteContext ExecuteContext)
```

#### Parameters

`StorageType` [TStorageType](CAMAPI.Extensions.TStorageType.md)

`ExtensionTypeId` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Key` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ExtensionManager_IIpcExtensionManager_SetAvailableVersions_System_String_CAMIPC_ExtensionManager_ICamIpcExtensionVersionList_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetAvailableVersions\(string, ICamIpcExtensionVersionList, ref TExecuteContext\)

```csharp
void SetAvailableVersions(string LibraryId, ICamIpcExtensionVersionList Versions, ref TExecuteContext ExecuteContext)
```

#### Parameters

`LibraryId` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Versions` [ICamIpcExtensionVersionList](CAMIPC.ExtensionManager.ICamIpcExtensionVersionList.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ExtensionManager_IIpcExtensionManager_SetExtensionDisabled_CAMAPI_Extensions_TStorageType_System_String_System_Boolean_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetExtensionDisabled\(TStorageType, string, bool, ref TExecuteContext\)

```csharp
void SetExtensionDisabled(TStorageType StorageType, string ExtensionTypeId, bool Disabled, ref TExecuteContext ExecuteContext)
```

#### Parameters

`StorageType` [TStorageType](CAMAPI.Extensions.TStorageType.md)

`ExtensionTypeId` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Disabled` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ExtensionManager_IIpcExtensionManager_SetExtensionSetting_CAMAPI_Extensions_TStorageType_System_String_System_String_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetExtensionSetting\(TStorageType, string, string, string, ref TExecuteContext\)

```csharp
void SetExtensionSetting(TStorageType StorageType, string ExtensionTypeId, string Key, string Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`StorageType` [TStorageType](CAMAPI.Extensions.TStorageType.md)

`ExtensionTypeId` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Key` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Value` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ExtensionManager_IIpcExtensionManager_SetFieldInherited_CAMAPI_Extensions_TStorageType_System_String_CAMAPI_Extensions_TStorageField_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetFieldInherited\(TStorageType, string, TStorageField, ref TExecuteContext\)

```csharp
void SetFieldInherited(TStorageType StorageType, string EntityIdent, TStorageField field, ref TExecuteContext ExecuteContext)
```

#### Parameters

`StorageType` [TStorageType](CAMAPI.Extensions.TStorageType.md)

`EntityIdent` [string](https://learn.microsoft.com/dotnet/api/system.string)

`field` [TStorageField](CAMAPI.Extensions.TStorageField.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ExtensionManager_IIpcExtensionManager_SetLibraryDisabled_CAMAPI_Extensions_TStorageType_System_String_System_Boolean_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetLibraryDisabled\(TStorageType, string, bool, ref TExecuteContext\)

```csharp
void SetLibraryDisabled(TStorageType StorageType, string LibraryPath, bool Disabled, ref TExecuteContext ExecuteContext)
```

#### Parameters

`StorageType` [TStorageType](CAMAPI.Extensions.TStorageType.md)

`LibraryPath` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Disabled` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ExtensionManager_IIpcExtensionManager_UnRegisterLibrary_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> UnRegisterLibrary\(string, ref TExecuteContext\)

```csharp
void UnRegisterLibrary(string LibraryPath, ref TExecuteContext ExecuteContext)
```

#### Parameters

`LibraryPath` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

