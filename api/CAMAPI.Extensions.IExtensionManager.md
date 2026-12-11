# <a id="CAMAPI_Extensions_IExtensionManager"></a> Interface IExtensionManager

Namespace: [CAMAPI.Extensions](CAMAPI.Extensions.md)  
Assembly: CAMAPI.Extensions.dll  

```csharp
[Guid("5F953309-EC6F-4C54-A1BF-6C0B42A57C71")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface IExtensionManager
```

## Properties

### <a id="CAMAPI_Extensions_IExtensionManager_ApiDependencies"></a> ApiDependencies

```csharp
IListString ApiDependencies { get; }
```

#### Property Value

 [IListString](CAMAPI.Generic.List.IListString.md)

### <a id="CAMAPI_Extensions_IExtensionManager_ApiVersion"></a> ApiVersion

```csharp
string ApiVersion { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_Extensions_IExtensionManager_InstallFolderSupported"></a> InstallFolderSupported

```csharp
bool InstallFolderSupported { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_Extensions_IExtensionManager_Logger"></a> Logger

```csharp
IExtensionLogger Logger { get; }
```

#### Property Value

 [IExtensionLogger](CAMAPI.Extensions.IExtensionLogger.md)

### <a id="CAMAPI_Extensions_IExtensionManager_UpdateStamp"></a> UpdateStamp

```csharp
ulong UpdateStamp { get; }
```

#### Property Value

 [ulong](https://learn.microsoft.com/dotnet/api/system.uint64)

## Methods

### <a id="CAMAPI_Extensions_IExtensionManager_AddExtension_CAMAPI_Extensions_TStorageType_System_String_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> AddExtension\(TStorageType, string, string, out TResultStatus\)

```csharp
void AddExtension(TStorageType StorageType, string LibraryPath, string ExtensionTypeId, out TResultStatus ret)
```

#### Parameters

`StorageType` [TStorageType](CAMAPI.Extensions.TStorageType.md)

`LibraryPath` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExtensionTypeId` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_Extensions_IExtensionManager_CreateExtension_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> CreateExtension\(string, out TResultStatus\)

```csharp
IExtension CreateExtension(string ExtensionTypeId, out TResultStatus ret)
```

#### Parameters

`ExtensionTypeId` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IExtension](CAMAPI.Extensions.IExtension.md)

### <a id="CAMAPI_Extensions_IExtensionManager_CreateExtensionTypeInfo_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> CreateExtensionTypeInfo\(string, out TResultStatus\)

```csharp
IExtensionTypeInfo CreateExtensionTypeInfo(string ExtensionTypeGroupId, out TResultStatus ret)
```

#### Parameters

`ExtensionTypeGroupId` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IExtensionTypeInfo](CAMAPI.Extensions.IExtensionTypeInfo.md)

### <a id="CAMAPI_Extensions_IExtensionManager_CreateExtensionVersion"></a> CreateExtensionVersion\(\)

```csharp
ICamApiExtensionVersion CreateExtensionVersion()
```

#### Returns

 [ICamApiExtensionVersion](CAMAPI.Extensions.ICamApiExtensionVersion.md)

### <a id="CAMAPI_Extensions_IExtensionManager_CreateExtensionVersionList"></a> CreateExtensionVersionList\(\)

```csharp
ICamApiExtensionVersionList CreateExtensionVersionList()
```

#### Returns

 [ICamApiExtensionVersionList](CAMAPI.Extensions.ICamApiExtensionVersionList.md)

### <a id="CAMAPI_Extensions_IExtensionManager_CreateExtensionsByGroups_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> CreateExtensionsByGroups\(string, out TResultStatus\)

```csharp
IListExtension CreateExtensionsByGroups(string ExtensionGroups, out TResultStatus ret)
```

#### Parameters

`ExtensionGroups` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IListExtension](CAMAPI.Extensions.IListExtension.md)

### <a id="CAMAPI_Extensions_IExtensionManager_CreateLibrarySettings"></a> CreateLibrarySettings\(\)

```csharp
ICamApiExtensionLibrarySettings CreateLibrarySettings()
```

#### Returns

 [ICamApiExtensionLibrarySettings](CAMAPI.Extensions.ICamApiExtensionLibrarySettings.md)

### <a id="CAMAPI_Extensions_IExtensionManager_FinalizeExtensions_CAMAPI_ResultStatus_TResultStatus__"></a> FinalizeExtensions\(out TResultStatus\)

```csharp
void FinalizeExtensions(out TResultStatus ret)
```

#### Parameters

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_Extensions_IExtensionManager_FreeExtension_System_Int64_CAMAPI_ResultStatus_TResultStatus__"></a> FreeExtension\(long, out TResultStatus\)

```csharp
void FreeExtension(long ExtensionInstanceId, out TResultStatus ret)
```

#### Parameters

`ExtensionInstanceId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_Extensions_IExtensionManager_FreeExtensionsByTypeId_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> FreeExtensionsByTypeId\(string, out TResultStatus\)

```csharp
void FreeExtensionsByTypeId(string ExtensionTypeId, out TResultStatus ret)
```

#### Parameters

`ExtensionTypeId` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_Extensions_IExtensionManager_FreeLibrary_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> FreeLibrary\(string, out TResultStatus\)

```csharp
void FreeLibrary(string LibraryPath, out TResultStatus ret)
```

#### Parameters

`LibraryPath` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_Extensions_IExtensionManager_GetExtension_System_Int64_CAMAPI_ResultStatus_TResultStatus__"></a> GetExtension\(long, out TResultStatus\)

```csharp
IExtension GetExtension(long ExtensionInstanceId, out TResultStatus ret)
```

#### Parameters

`ExtensionInstanceId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IExtension](CAMAPI.Extensions.IExtension.md)

### <a id="CAMAPI_Extensions_IExtensionManager_GetExtensionDisabled_CAMAPI_Extensions_TStorageType_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> GetExtensionDisabled\(TStorageType, string, out TResultStatus\)

```csharp
bool GetExtensionDisabled(TStorageType StorageType, string ExtensionTypeId, out TResultStatus ret)
```

#### Parameters

`StorageType` [TStorageType](CAMAPI.Extensions.TStorageType.md)

`ExtensionTypeId` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_Extensions_IExtensionManager_GetExtensionDisabledFinal_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> GetExtensionDisabledFinal\(string, out TResultStatus\)

```csharp
bool GetExtensionDisabledFinal(string ExtensionTypeId, out TResultStatus ret)
```

#### Parameters

`ExtensionTypeId` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_Extensions_IExtensionManager_GetExtensionPriority_CAMAPI_Extensions_TStorageType_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> GetExtensionPriority\(TStorageType, string, out TResultStatus\)

```csharp
int GetExtensionPriority(TStorageType StorageType, string ExtensionTypeId, out TResultStatus ret)
```

#### Parameters

`StorageType` [TStorageType](CAMAPI.Extensions.TStorageType.md)

`ExtensionTypeId` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_Extensions_IExtensionManager_GetExtensionPriorityFinal_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> GetExtensionPriorityFinal\(string, out TResultStatus\)

```csharp
int GetExtensionPriorityFinal(string ExtensionTypeId, out TResultStatus ret)
```

#### Parameters

`ExtensionTypeId` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_Extensions_IExtensionManager_GetExtensionSetting_System_String_System_String_System_Boolean__CAMAPI_ResultStatus_TResultStatus__"></a> GetExtensionSetting\(string, string, out bool, out TResultStatus\)

```csharp
string GetExtensionSetting(string ExtensionTypeId, string Key, out bool found, out TResultStatus ret)
```

#### Parameters

`ExtensionTypeId` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Key` [string](https://learn.microsoft.com/dotnet/api/system.string)

`found` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_Extensions_IExtensionManager_GetExtensionSettingKeys_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> GetExtensionSettingKeys\(string, out TResultStatus\)

```csharp
IListString GetExtensionSettingKeys(string ExtensionTypeId, out TResultStatus ret)
```

#### Parameters

`ExtensionTypeId` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IListString](CAMAPI.Generic.List.IListString.md)

### <a id="CAMAPI_Extensions_IExtensionManager_GetExtensionSettingSourceLevel_System_String_System_String_System_Boolean__System_Boolean__CAMAPI_ResultStatus_TResultStatus__"></a> GetExtensionSettingSourceLevel\(string, string, out bool, out bool, out TResultStatus\)

```csharp
TStorageType GetExtensionSettingSourceLevel(string ExtensionTypeId, string Key, out bool found, out bool fromDefault, out TResultStatus ret)
```

#### Parameters

`ExtensionTypeId` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Key` [string](https://learn.microsoft.com/dotnet/api/system.string)

`found` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`fromDefault` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TStorageType](CAMAPI.Extensions.TStorageType.md)

### <a id="CAMAPI_Extensions_IExtensionManager_GetExtensionTypeGroup_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> GetExtensionTypeGroup\(string, out TResultStatus\)

```csharp
IExtensionTypeGroup GetExtensionTypeGroup(string ExtensionTypeGroupId, out TResultStatus ret)
```

#### Parameters

`ExtensionTypeGroupId` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IExtensionTypeGroup](CAMAPI.Extensions.IExtensionTypeGroup.md)

### <a id="CAMAPI_Extensions_IExtensionManager_GetExtensionTypeGroups_CAMAPI_ResultStatus_TResultStatus__"></a> GetExtensionTypeGroups\(out TResultStatus\)

```csharp
IListString GetExtensionTypeGroups(out TResultStatus ret)
```

#### Parameters

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IListString](CAMAPI.Generic.List.IListString.md)

### <a id="CAMAPI_Extensions_IExtensionManager_GetExtensionTypeInfo_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> GetExtensionTypeInfo\(string, out TResultStatus\)

```csharp
IExtensionTypeInfo GetExtensionTypeInfo(string ExtensionTypeId, out TResultStatus ret)
```

#### Parameters

`ExtensionTypeId` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IExtensionTypeInfo](CAMAPI.Extensions.IExtensionTypeInfo.md)

### <a id="CAMAPI_Extensions_IExtensionManager_GetExtensionTypeInfos_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> GetExtensionTypeInfos\(string, out TResultStatus\)

```csharp
IListExtensionTypeInfo GetExtensionTypeInfos(string ExtensionTypeGroup, out TResultStatus ret)
```

#### Parameters

`ExtensionTypeGroup` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IListExtensionTypeInfo](CAMAPI.Extensions.IListExtensionTypeInfo.md)

### <a id="CAMAPI_Extensions_IExtensionManager_GetExtensionTypeInfosFromLibrary_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> GetExtensionTypeInfosFromLibrary\(string, out TResultStatus\)

```csharp
IListExtensionTypeInfo GetExtensionTypeInfosFromLibrary(string LibraryPath, out TResultStatus ret)
```

#### Parameters

`LibraryPath` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IListExtensionTypeInfo](CAMAPI.Extensions.IListExtensionTypeInfo.md)

### <a id="CAMAPI_Extensions_IExtensionManager_GetExtensionsByTypeId_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> GetExtensionsByTypeId\(string, out TResultStatus\)

```csharp
IListExtension GetExtensionsByTypeId(string ExtensionTypeId, out TResultStatus ret)
```

#### Parameters

`ExtensionTypeId` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IListExtension](CAMAPI.Extensions.IListExtension.md)

### <a id="CAMAPI_Extensions_IExtensionManager_GetFieldInherited_CAMAPI_Extensions_TStorageType_System_String_CAMAPI_Extensions_TStorageField_CAMAPI_ResultStatus_TResultStatus__"></a> GetFieldInherited\(TStorageType, string, TStorageField, out TResultStatus\)

```csharp
bool GetFieldInherited(TStorageType StorageType, string EntityIdent, TStorageField field, out TResultStatus ret)
```

#### Parameters

`StorageType` [TStorageType](CAMAPI.Extensions.TStorageType.md)

`EntityIdent` [string](https://learn.microsoft.com/dotnet/api/system.string)

`field` [TStorageField](CAMAPI.Extensions.TStorageField.md)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_Extensions_IExtensionManager_GetLibrariesInfo"></a> GetLibrariesInfo\(\)

```csharp
IListExtensionLibraryInfo GetLibrariesInfo()
```

#### Returns

 [IListExtensionLibraryInfo](CAMAPI.Extensions.IListExtensionLibraryInfo.md)

### <a id="CAMAPI_Extensions_IExtensionManager_GetLibraryDisabled_CAMAPI_Extensions_TStorageType_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> GetLibraryDisabled\(TStorageType, string, out TResultStatus\)

```csharp
bool GetLibraryDisabled(TStorageType StorageType, string LibraryPath, out TResultStatus ret)
```

#### Parameters

`StorageType` [TStorageType](CAMAPI.Extensions.TStorageType.md)

`LibraryPath` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_Extensions_IExtensionManager_GetLibraryDisabledFinal_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> GetLibraryDisabledFinal\(string, out TResultStatus\)

```csharp
bool GetLibraryDisabledFinal(string LibraryPath, out TResultStatus ret)
```

#### Parameters

`LibraryPath` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_Extensions_IExtensionManager_GetLibraryInfo_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> GetLibraryInfo\(string, out TResultStatus\)

```csharp
IExtensionLibraryInfo GetLibraryInfo(string ExtensionTypeId, out TResultStatus ret)
```

#### Parameters

`ExtensionTypeId` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IExtensionLibraryInfo](CAMAPI.Extensions.IExtensionLibraryInfo.md)

### <a id="CAMAPI_Extensions_IExtensionManager_GetLibraryLoaded_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> GetLibraryLoaded\(string, out TResultStatus\)

```csharp
bool GetLibraryLoaded(string LibraryPath, out TResultStatus ret)
```

#### Parameters

`LibraryPath` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_Extensions_IExtensionManager_GetLibraryStorages_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> GetLibraryStorages\(string, out TResultStatus\)

```csharp
IListInteger GetLibraryStorages(string LibraryPath, out TResultStatus ret)
```

#### Parameters

`LibraryPath` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IListInteger](CAMAPI.Generic.List.IListInteger.md)

### <a id="CAMAPI_Extensions_IExtensionManager_GetPendingDeletionLibraries"></a> GetPendingDeletionLibraries\(\)

```csharp
IListExtensionLibraryInfo GetPendingDeletionLibraries()
```

#### Returns

 [IListExtensionLibraryInfo](CAMAPI.Extensions.IListExtensionLibraryInfo.md)

### <a id="CAMAPI_Extensions_IExtensionManager_GetSingletonExtension_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> GetSingletonExtension\(string, out TResultStatus\)

```csharp
IExtension GetSingletonExtension(string ExtensionTypeId, out TResultStatus ret)
```

#### Parameters

`ExtensionTypeId` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IExtension](CAMAPI.Extensions.IExtension.md)

### <a id="CAMAPI_Extensions_IExtensionManager_RegisterLibrary_CAMAPI_Extensions_TStorageType_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> RegisterLibrary\(TStorageType, string, out TResultStatus\)

```csharp
IExtensionLibraryInfo RegisterLibrary(TStorageType StorageType, string JsonFilePath, out TResultStatus ret)
```

#### Parameters

`StorageType` [TStorageType](CAMAPI.Extensions.TStorageType.md)

`JsonFilePath` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IExtensionLibraryInfo](CAMAPI.Extensions.IExtensionLibraryInfo.md)

### <a id="CAMAPI_Extensions_IExtensionManager_RegisterLibraryFromFolder_CAMAPI_Extensions_TStorageType_System_String_CAMAPI_ResultStatus_TResultStatus__System_Boolean__"></a> RegisterLibraryFromFolder\(TStorageType, string, out TResultStatus, out bool\)

```csharp
IExtensionLibraryInfo RegisterLibraryFromFolder(TStorageType StorageType, string FolderPath, out TResultStatus ret, out bool needReload)
```

#### Parameters

`StorageType` [TStorageType](CAMAPI.Extensions.TStorageType.md)

`FolderPath` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

`needReload` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

#### Returns

 [IExtensionLibraryInfo](CAMAPI.Extensions.IExtensionLibraryInfo.md)

### <a id="CAMAPI_Extensions_IExtensionManager_ReloadStorage_CAMAPI_Extensions_TStorageType_CAMAPI_ResultStatus_TResultStatus__"></a> ReloadStorage\(TStorageType, out TResultStatus\)

```csharp
void ReloadStorage(TStorageType StorageType, out TResultStatus ret)
```

#### Parameters

`StorageType` [TStorageType](CAMAPI.Extensions.TStorageType.md)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_Extensions_IExtensionManager_RemoveExtension_CAMAPI_Extensions_TStorageType_System_String_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> RemoveExtension\(TStorageType, string, string, out TResultStatus\)

```csharp
void RemoveExtension(TStorageType StorageType, string LibraryPath, string ExtensionTypeId, out TResultStatus ret)
```

#### Parameters

`StorageType` [TStorageType](CAMAPI.Extensions.TStorageType.md)

`LibraryPath` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExtensionTypeId` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_Extensions_IExtensionManager_RemoveExtensionSetting_CAMAPI_Extensions_TStorageType_System_String_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> RemoveExtensionSetting\(TStorageType, string, string, out TResultStatus\)

```csharp
void RemoveExtensionSetting(TStorageType StorageType, string ExtensionTypeId, string Key, out TResultStatus ret)
```

#### Parameters

`StorageType` [TStorageType](CAMAPI.Extensions.TStorageType.md)

`ExtensionTypeId` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Key` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_Extensions_IExtensionManager_SetAvailableVersions_System_String_CAMAPI_Extensions_ICamApiExtensionVersionList_CAMAPI_ResultStatus_TResultStatus__"></a> SetAvailableVersions\(string, ICamApiExtensionVersionList, out TResultStatus\)

```csharp
void SetAvailableVersions(string LibraryId, ICamApiExtensionVersionList Versions, out TResultStatus ret)
```

#### Parameters

`LibraryId` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Versions` [ICamApiExtensionVersionList](CAMAPI.Extensions.ICamApiExtensionVersionList.md)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_Extensions_IExtensionManager_SetExtensionDisabled_CAMAPI_Extensions_TStorageType_System_String_System_Boolean_CAMAPI_ResultStatus_TResultStatus__"></a> SetExtensionDisabled\(TStorageType, string, bool, out TResultStatus\)

```csharp
void SetExtensionDisabled(TStorageType StorageType, string ExtensionTypeId, bool Disabled, out TResultStatus ret)
```

#### Parameters

`StorageType` [TStorageType](CAMAPI.Extensions.TStorageType.md)

`ExtensionTypeId` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Disabled` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_Extensions_IExtensionManager_SetExtensionPriority_CAMAPI_Extensions_TStorageType_System_String_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> SetExtensionPriority\(TStorageType, string, int, out TResultStatus\)

```csharp
void SetExtensionPriority(TStorageType StorageType, string ExtensionTypeId, int Priority, out TResultStatus ret)
```

#### Parameters

`StorageType` [TStorageType](CAMAPI.Extensions.TStorageType.md)

`ExtensionTypeId` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Priority` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_Extensions_IExtensionManager_SetExtensionSetting_CAMAPI_Extensions_TStorageType_System_String_System_String_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> SetExtensionSetting\(TStorageType, string, string, string, out TResultStatus\)

```csharp
void SetExtensionSetting(TStorageType StorageType, string ExtensionTypeId, string Key, string Value, out TResultStatus ret)
```

#### Parameters

`StorageType` [TStorageType](CAMAPI.Extensions.TStorageType.md)

`ExtensionTypeId` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Key` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Value` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_Extensions_IExtensionManager_SetFieldInherited_CAMAPI_Extensions_TStorageType_System_String_CAMAPI_Extensions_TStorageField_CAMAPI_ResultStatus_TResultStatus__"></a> SetFieldInherited\(TStorageType, string, TStorageField, out TResultStatus\)

```csharp
void SetFieldInherited(TStorageType StorageType, string EntityIdent, TStorageField field, out TResultStatus ret)
```

#### Parameters

`StorageType` [TStorageType](CAMAPI.Extensions.TStorageType.md)

`EntityIdent` [string](https://learn.microsoft.com/dotnet/api/system.string)

`field` [TStorageField](CAMAPI.Extensions.TStorageField.md)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_Extensions_IExtensionManager_SetLibraryDisabled_CAMAPI_Extensions_TStorageType_System_String_System_Boolean_CAMAPI_ResultStatus_TResultStatus__"></a> SetLibraryDisabled\(TStorageType, string, bool, out TResultStatus\)

```csharp
void SetLibraryDisabled(TStorageType StorageType, string LibraryPath, bool Disabled, out TResultStatus ret)
```

#### Parameters

`StorageType` [TStorageType](CAMAPI.Extensions.TStorageType.md)

`LibraryPath` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Disabled` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_Extensions_IExtensionManager_UnRegisterLibrary_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> UnRegisterLibrary\(string, out TResultStatus\)

```csharp
void UnRegisterLibrary(string LibraryPath, out TResultStatus ret)
```

#### Parameters

`LibraryPath` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

