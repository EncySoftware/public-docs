# <a id="CAMIPC_DotnetHelper_ExtensionVersionListHelper"></a> Class ExtensionVersionListHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcExtensionVersionList](CAMIPC.ExtensionManager.ICamIpcExtensionVersionList.md)

```csharp
public static class ExtensionVersionListHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ExtensionVersionListHelper](CAMIPC.DotnetHelper.ExtensionVersionListHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_ExtensionVersionListHelper_Add_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_ICamIpcExtensionVersionList__CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_ICamIpcExtensionVersion__"></a> Add\(ComWrapper<ICamIpcExtensionVersionList\>, ComWrapper<ICamIpcExtensionVersion\>\)

Add a copy of a version created by CreateExtensionVersion; throws when its Version is empty or the list already
has a version with the same Version text, compared ignoring case

```csharp
public static void Add(this ComWrapper<ICamIpcExtensionVersionList> listCom, ComWrapper<ICamIpcExtensionVersion> versionCom)
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcExtensionVersionList](CAMIPC.ExtensionManager.ICamIpcExtensionVersionList.md)\>

`versionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcExtensionVersion](CAMIPC.ExtensionManager.ICamIpcExtensionVersion.md)\>

### <a id="CAMIPC_DotnetHelper_ExtensionVersionListHelper_Count_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_ICamIpcExtensionVersionList__"></a> Count\(ComWrapper<ICamIpcExtensionVersionList\>\)

Count of versions

```csharp
public static int Count(this ComWrapper<ICamIpcExtensionVersionList> listCom)
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcExtensionVersionList](CAMIPC.ExtensionManager.ICamIpcExtensionVersionList.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_ExtensionVersionListHelper_GetItem_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_ICamIpcExtensionVersionList__System_Int32_"></a> GetItem\(ComWrapper<ICamIpcExtensionVersionList\>, int\)

Version by zero-based index

```csharp
public static ComWrapper<ICamIpcExtensionVersion> GetItem(this ComWrapper<ICamIpcExtensionVersionList> listCom, int index)
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcExtensionVersionList](CAMIPC.ExtensionManager.ICamIpcExtensionVersionList.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcExtensionVersion](CAMIPC.ExtensionManager.ICamIpcExtensionVersion.md)\>

### <a id="CAMIPC_DotnetHelper_ExtensionVersionListHelper_GetStoreLink_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_ICamIpcExtensionVersionList__"></a> GetStoreLink\(ComWrapper<ICamIpcExtensionVersionList\>\)

Link that opens the card of the extension in the extension store of the start page; open it through the shell.
Versions are installed by the store, not by the extension

```csharp
public static string GetStoreLink(this ComWrapper<ICamIpcExtensionVersionList> listCom)
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcExtensionVersionList](CAMIPC.ExtensionManager.ICamIpcExtensionVersionList.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_ExtensionVersionListHelper_SetStoreLink_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_ICamIpcExtensionVersionList__System_String_"></a> SetStoreLink\(ComWrapper<ICamIpcExtensionVersionList\>, string\)

Set link that opens the card of the extension in the extension store of the start page

```csharp
public static void SetStoreLink(this ComWrapper<ICamIpcExtensionVersionList> listCom, string value)
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcExtensionVersionList](CAMIPC.ExtensionManager.ICamIpcExtensionVersionList.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

